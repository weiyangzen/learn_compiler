# Research: sources/llvm-project/compiler-rt/test/builtins/TestCases/Darwin/platform_version_check_test.c

## Purpose
Validates Darwin platform-version availability helpers by checking platform and version queries compiled with platform metadata.

## Important APIs/Data Structures
- External/runtime APIs declared or called prominently include `int32_t __isPlatformVersionAtLeast(uint32_t Platform, uint32_t Major,`, `int32_t __isPlatformOrVariantPlatformVersionAtLeast(`.
- Local entry points/helpers: `exit`, `main`.
- Important sanitizer or platform hooks present in the file: `__isPlatformVersionAtLeast`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `exit`, `main`.

## Dependencies
- Builtins tests depend on `%clang_builtins`, `%librt`, `%run`, compiler-rt builtin headers such as `int_lib.h`/`fp_test.h` when included, and target features emitted by the builtins CMake/lit configuration.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clang %s -o %t -mmacosx-version-min=10.7 -framework CoreFoundation -DMAJOR=%macos_version_major -DMINOR=%macos_version_minor -DSUBMINOR=%macos_version_subminor` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- Target-specific ABI/platform assumptions mean host-only edits may pass locally while failing on the intended architecture or OS.

## Test/Build Signals
- 2 `RUN` directive(s) describe the build/run matrix.
- Representative run coverage: `%clang %s -o %t -mmacosx-version-min=10.7 -framework CoreFoundation -DMAJOR=%macos_version_major -DMINOR=%macos_version_minor -DSUBMINOR=%macos_version_subminor; %run %t`.
