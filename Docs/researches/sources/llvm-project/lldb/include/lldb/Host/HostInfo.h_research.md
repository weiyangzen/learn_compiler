# Research: sources/llvm-project/lldb/include/lldb/Host/HostInfo.h

## Purpose
Selects the platform-specific `HostInfo` implementation type used to query static host properties.

## Important APIs/Data Structures
`HostInfo` is typedefed or aliased to the platform implementation, with this wrapper exposing the uniform include path.

## Control Flow
Preprocessor platform checks include the correct implementation header. Consumers call `HostInfo` APIs without knowing whether the backing class is POSIX, macOS, Linux, Windows, or another host variant.

## Dependencies
Depends on platform-specific host-info headers selected by macros and on `HostInfoBase` as the common contract.

## Integration Points
Used throughout LLDB for host architecture, paths, environment, and toolchain location queries.

## Risks
Incorrect platform selection gives either build failures or wrong host paths/architectures. API compatibility across platform implementations must stay aligned.

## Test/Build Signals
Build across supported platforms is the key signal. Tests should verify host triple/arch, path discovery, and user/cache/temp directory queries in each platform configuration.
