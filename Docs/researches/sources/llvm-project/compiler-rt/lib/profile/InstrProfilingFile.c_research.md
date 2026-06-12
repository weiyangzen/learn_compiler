# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfilingFile.c

## Purpose
This file implements raw profile output to files. It handles filename pattern parsing, precedence among default/command-line/environment/runtime API sources, online merging, continuous mode setup, file-object overrides, target-specific custom profiles, and atexit registration.

## Important APIs/Data Structures
Important public APIs include `__llvm_profile_initialize_file`, `__llvm_profile_initialize`, `__llvm_profile_set_filename`, `__llvm_profile_write_file`, `__llvm_profile_dump`, `__llvm_profile_register_write_file_atexit`, `__llvm_profile_set_file_object`, `__llvm_profile_get_path_prefix`, `__llvm_profile_get_filename`, and `__llvm_write_custom_profile`. Key internal structures are `ProfileNameSpecifier` and `lprofFilename`.

## Control Flow
Initialization chooses a filename from `LLVM_PROFILE_FILE`, command-line profile name, or default. Pattern parsing handles `%p`, `%h`, `%t`, `%b`, `%c`, and `%m`/`%Nm`, updating merge and continuous-mode state. Write flow resolves the current filename, checks runtime/profile version compatibility, opens or locks the file, optionally merges existing compatible data, writes via `lprofWriteData`, and closes or flushes. Continuous mode writes an initial profile then maps counters/bitmap into the raw profile file.

## Dependencies
The file depends on `InstrProfiling.h`, `InstrProfilingInternal.h`, `InstrProfilingPort.h`, and `InstrProfilingUtil.h`. It uses filesystem, mmap, Windows mmap shim, locking, binary ID writing, profile merge APIs, value-profile reader hooks, and platform counter-bias variables.

## Integration Points
This is the main file-output integration point for instrumented programs. It interacts with platform section providers, buffer layout helpers, merge logic, utility locking/mapping functions, and atexit registration.

## Risks
Filename pattern precedence and substitutions are behaviorally sensitive. Continuous mode differs across Mach-O, ELF/COFF/XCOFF, and unsupported platforms. Online merging depends on file locks and compatibility checks; weak locking or incompatible profiles can cause warnings or failed writes.

## Test/Build Signals
Key runtime signals include successful creation of `default.profraw` or pattern-derived names, correct `%m` pool naming, compatible online merge, continuous-mode mmap success, and atexit dump registration. Build excludes this file on Fuchsia and baremetal configurations.
