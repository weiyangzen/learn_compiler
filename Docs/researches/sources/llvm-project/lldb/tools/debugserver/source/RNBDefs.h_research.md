# Research: sources/llvm-project/lldb/tools/debugserver/source/RNBDefs.h

## Purpose

This header defines shared remote-nub macros, architecture naming, version-symbol indirection, the `RNBRemote` shared pointer type, basic RNB error codes, logging bit masks, and the global remote pointer declaration.

## Important APIs and Data Structures

- `CONCAT`, `CONCAT2`, `STRINGIZE`, and `STRINGIZE2` provide macro concatenation/stringification helpers.
- `DEBUGSERVER_PROGRAM_SYMBOL` and `DEBUGSERVER_PROGRAM_NAME` default the program identity to `debugserver`.
- `DEBUGSERVER_VERSION_NUM` and `DEBUGSERVER_VERSION_STR` map to symbol-specific version variables through macro concatenation.
- `RNB_ARCH` is selected from compiler architecture macros: `i386`, `x86_64`, `arm64`, or `armv7`; unsupported architectures produce a preprocessor error.
- `RNBRemoteSP` is `std::shared_ptr<RNBRemote>`.
- `rnb_err_t` defines `rnb_success`, `rnb_err`, and `rnb_not_connected`.
- `LOG_RNB_*` constants allocate logging categories above the DNB low-user log bit range.
- `extern RNBRemoteSP g_remoteSP` declares the global remote instance pointer.

## Control Flow

There is no runtime control flow in this header. Compile-time macro selection determines program/version symbol names, architecture string, and logging bit constants.

## Dependencies

The header includes `DNBDefs.h` for nub types and log bit foundations such as `LOG_LO_USER`, and `<memory>` for `std::shared_ptr`. It forward-declares `RNBRemote`.

## Integration Points

Most remote-protocol files can include this header to share the architecture string, logging categories, global remote pointer type, and error codes. `RNBContext.cpp` uses `g_remoteSP` through `RNBRemoteSP`, and logging calls use `LOG_RNB_PROC` and related masks.

## Risks

- Unsupported compiler architecture macros fail the build with `#error undefined architecture`.
- Version macro indirection depends on externally provided `debugserver`-style version symbols matching the configured program symbol.
- `LOG_RNB_ALL` is a broad mask over all user bits at and above `LOG_LO_USER`; changes to DNB logging bit allocation can affect category overlap.
- `g_remoteSP` is global shared state, so lifetime and concurrency discipline are enforced outside this header.

## Test and Build Signals

Build signals include successful preprocessing on each supported architecture and successful linkage of the expected version symbols and `g_remoteSP` definition. Logging tests should verify category masks line up with DNB logging configuration. API-level checks can confirm `RNB_ARCH` and `DEBUGSERVER_PROGRAM_NAME` expand as expected for configured builds.
