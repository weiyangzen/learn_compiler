# Research: sources/llvm-project/lldb/source/Plugins/Process/FreeBSD-Kernel-Core/CMakeLists.txt

## Purpose
Defines generated properties and the FreeBSD-only kernel core process plugin build.

## Important APIs/data structures
`lldb_tablegen` for `ProcessFreeBSDKernelCoreProperties`, `add_lldb_library(lldbPluginProcessFreeBSDKernelCore PLUGIN ...)`, architecture register-context sources, `ThreadFreeBSDKernelCore.cpp`, and link dependency on `kvm`.

## Control flow
TableGen emits property definitions, enum definitions, and JSON. On FreeBSD hosts, CMake builds the plugin with process, thread, and architecture register-context sources and adds dependencies on the generated property targets.

## Dependencies
Depends on LLDB TableGen infrastructure, LLVM Support, LLDB core/target libraries, and FreeBSD `libkvm`.

## Integration points
Enables the `freebsd-kernel-core` postmortem process plugin in FreeBSD LLDB builds.

## Risks
The plugin is host-gated to FreeBSD because it uses `kvm`. Generated property dependencies must exist before compiling the process implementation.

## Test/build signals
Successful generation of property includes and linking against `kvm` are the key build signals.
