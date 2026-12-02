# Tiriri Pool Pointer (Android)

This is version 1: a manually adjustable floating guide overlay. It does not read TuchezePool's internal data, detect balls, or automate shots. The guide starts at a fixed approximate screen position and can be adjusted with the floating bar.

## Build on GitHub Actions
1. Create a new GitHub repository named `tiriri-pool-pointer`.
2. Upload the contents of this project ZIP into the repository (extract the ZIP on your phone first if your file manager supports it).
3. Create `.github/workflows/build.yml` using the separate workflow file supplied with this project.
4. Open Actions and run `Build Tiriri Pool Pointer`.
5. Download `tiriri-pool-pointer-debug-apk` from the completed workflow run's Artifacts section.
6. Install the APK. Open the app, allow display over other apps, then tap Start Pointer.

## Use
Open TuchezePool in landscape and enter 8-Ball Practice. The floating bar provides angle minus/plus (2 degrees), line length minus/plus, line visibility, and close.

The first build is a prototype. Screen layouts and Android overlay permission behavior vary by device. Smart screen analysis is a later feature and will require explicit screen-capture permission.
