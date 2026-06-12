# Research: sources/llvm-project/compiler-rt/lib/asan/scripts/asan_device_setup

## Purpose
`asan_device_setup` is a Bash utility that installs or reverts ASan runtime support on Android devices by pushing the ASan runtime library, wrapping zygote `app_process`, setting `LD_PRELOAD`, handling SELinux contexts, and restarting Android services.

## Important APIs/Data Structures
- Command-line options: `--revert`, `--device`, `--lib`, `--extra-options`, and `--use-su`.
- ADB helper functions abstract push, pull, remount, shell, root, and wait behavior, with optional `su -c`.
- `get_device_arch()` maps Android ABI to ASan runtime architecture names and optional 64-bit companion architecture.
- Runtime names include `libclang_rt.asan-$ARCH-android.so` and symlink `symlink-to-libclang_rt.asan`.
- Generated wrappers set `ASAN_OPTIONS`, `ASAN_ACTIVATION_OPTIONS`, and `LD_PRELOAD`.

## Control Flow
The script parses options, configures `ADB`, validates optional `su`, remounts `/system`, detects architecture and Android release, and either reverts an existing install or prepares a new one. Installation locates the ASan runtime library, pulls current device files into a temp snapshot, generates app-process and command wrappers, compares old/new trees, optionally relaxes SELinux enforcement, pushes changed files, creates runtime symlinks, handles Android O linker config, restarts services, and removes the temp directory.

## Dependencies
The script depends on Bash, `adb`, Android system layout under `/system`, root or `su` permissions, standard shell tools (`grep`, `sed`, `mktemp`, `diff`, `sort`, `tail`, `cp`, `mv`), and compiler-rt ASan Android runtime library naming.

## Integration Points
- Installed through the Android-only CMake script target.
- Used by developers or tests to prepare devices for ASan-instrumented Android applications and zygote-started processes.
- `ASAN_ACTIVATION_OPTIONS=include_if_exists=/data/local/tmp/asan.options.%b` integrates per-binary activation options.

## Risks
- The script mutates `/system` files and symlinks; failed partial installs can disrupt zygote startup until reverted.
- Android release-specific behavior is encoded for pre-L, Android N `LD_PRELOAD` parsing, and Android O linker namespaces.
- SELinux context and enforcement handling is device-dependent.
- ABI detection supports x86, armeabi, and arm64-v8a patterns; other ABIs exit as unrecognized.

## Test/Build Signals
- Dry-run-style validation can compare generated temp trees, but full testing requires rooted Android devices or emulators.
- Revert tests should cover pre-L, 32-bit, and 64-bit installation layouts.
- Install tests should verify runtime libraries, symlinks, wrappers, SELinux contexts, Android O linker config save/restore, and service restart behavior.
