# Research: sources/llvm-project/libc/lib/CMakeLists.txt

## Purpose
`sources/llvm-project/libc/lib/CMakeLists.txt` defines how LLVM libc archive and bitcode libraries are assembled and installed from configured entrypoint lists. It switches between full-build archives (`c`, `m`, `mvec`) and the single `llvmlibc` archive for non-full builds.

## Important APIs/Data Structures
Important CMake data structures are `libc_archive_targets`, `libc_archive_names`, `libc_archive_entrypoint_lists`, `added_archive_targets`, and `added_bitcode_targets`. Build APIs used include `add_entrypoint_library`, `add_dependencies`, `add_bitcode_entrypoint_library`, `add_custom_target`, `add_custom_target`, and custom targets are `install-libc`, `install-libc-stripped`.

## Control Flow
Control flow initializes archive lists based on `LLVM_LIBC_FULL_BUILD`, iterates them with `foreach(... ZIP_LISTS ...)`, skips missing entrypoint lists, creates archive libraries, optionally links headers/startup dependencies, emits GPU bitcode libraries when `LIBC_TARGET_OS_IS_GPU`, installs archives/bitcode, and defines `install-libc` plus `install-libc-stripped`.

## Dependencies
Dependencies are configured entrypoint variables (`TARGET_LIBC_ENTRYPOINTS`, `TARGET_LIBM_ENTRYPOINTS`, `TARGET_LIBMVEC_ENTRYPOINTS`, or `TARGET_LLVMLIBC_ENTRYPOINTS`), helper CMake functions `add_entrypoint_library` and `add_bitcode_entrypoint_library`, `libc-headers`, optional `libc-startup`, and install directory variables.

## Integration Points
This is the integration point between collected libc entrypoints and installable libraries. It also ties full builds to header/startup installation and GPU builds to installable `.bc` artifacts.

## Risks
Risks include silently skipping an archive when its entrypoint list is empty, archive/output-name mismatches, missing startup/header dependencies in full builds, and GPU bitcode target naming or install-path drift.

## Test/Build Signals
Build signals are creation of expected `libc`, `libm`, `libmvec`, or `llvmlibc` targets and successful `install-libc`/`install-libc-stripped`. Test signals include CMake configuration in full, overlay, baremetal, and GPU modes.
