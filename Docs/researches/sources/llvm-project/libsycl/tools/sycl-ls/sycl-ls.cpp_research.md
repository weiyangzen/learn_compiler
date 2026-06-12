# Research: sources/llvm-project/libsycl/tools/sycl-ls/sycl-ls.cpp

## Purpose
This file implements the `sycl-ls` utility, which lists platforms and devices discovered through the SYCL runtime.

## Important APIs/Data Structures
Important helpers are `getBackendName`, `getDeviceTypeName`, `printDeviceInfo`, and `printSelectorChoice`. `main` uses LLVM command-line parsing and public SYCL APIs for platform/device enumeration and selectors.

## Control Flow
The tool parses `--verbose`/`-v`, gets all platforms, prints concise lines for every device, and in verbose mode prints platform details, device details, and built-in selector choices. SYCL exceptions are caught and reported to stderr with failure exit status.

## Dependencies
The file depends on `<sycl/sycl.hpp>`, LLVM `CommandLine`, and `<iostream>`. It exercises platform/device info descriptors and selector functions.

## Integration Points
Lit configuration runs this tool to derive `any-device` features from lines shaped like `[backend:device]`. It also provides a user-facing diagnostic surface for the runtime discovery code.

## Risks
`getBackendName` has no default for future backend enum values beyond returning an empty string after the switch. Lit parsing depends on concise output format, so changes to bracketed prefixes can break test feature detection.

## Test/Build Signals
`lit.cfg.py` fails if `sycl-ls` cannot be found or reports unsupported device strings. Manual `sycl-ls --verbose` is a broad smoke test for platform, device, info, and selector paths.
