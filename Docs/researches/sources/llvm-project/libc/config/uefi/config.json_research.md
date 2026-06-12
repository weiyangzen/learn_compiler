# Research: sources/llvm-project/libc/config/uefi/config.json

## Purpose
Configures errno behavior for UEFI LLVM libc builds.

## Important APIs/data structures
The JSON sets `LIBC_CONF_ERRNO_MODE` to `LIBC_ERRNO_MODE_SHARED` under the `errno` section.

## Control flow
Configuration tooling reads the static JSON value; there is no runtime branching in this file.

## Dependencies
Depends on the LLVM libc config system recognizing the errno mode key and shared errno mode constant.

## Integration points
Controls how the UEFI target implements or exposes `errno`, matching its minimal entrypoint/header surface.

## Risks
Shared errno may have different concurrency semantics than thread-local errno. UEFI runtime constraints make thread-local support platform-sensitive.

## Test/build signals
Generated config output and UEFI errno tests should confirm shared errno mode.
