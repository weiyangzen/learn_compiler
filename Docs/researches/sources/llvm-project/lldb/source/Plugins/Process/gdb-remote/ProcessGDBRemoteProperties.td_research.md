# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/ProcessGDBRemoteProperties.td

## Purpose
Defines TableGen-backed LLDB settings for the gdb-remote process plugin under `plugin.process.gdb-remote`.

## Important APIs/data structures
- `PacketTimeout` controls default remote packet timeout in seconds, with a longer sanitized-build default.
- `TargetDefinitionFile` names an optional file describing remote target registers.
- `UseSVR4` enables use of the `libraries-svr4` feature for loaded-module discovery when XML support is available.
- `UseGPacketForReading` allows forcing `g` packets for register reads.
- `PacketTestDelay` injects a millisecond delay before packets for testing.

## Control flow
The LLDB properties generator consumes this file and creates property accessors used by `ProcessGDBRemote` and related code. At runtime, debugger settings change protocol choices such as packet timeout, register-description source, library discovery, and artificial packet delays.

## Dependencies
Includes LLDB's `PropertiesBase.td`. The generated property code is consumed by the gdb-remote plugin and debugger setting infrastructure.

## Integration points
The path `plugin.process.gdb-remote` is exposed to users through LLDB settings. `ProcessGDBRemote::GetPacketTimeout`, `GetPacketTestDelay`, target-definition parsing, SVR4 module loading, and `m_use_g_packet_for_reading` are the primary consumers.

## Risks
Changing setting names, defaults, or types can alter user-visible behavior and test timing. The sanitized-build timeout conditional is important for slower instrumented runs. The `UseSVR4` description references XML support, so behavior depends on build configuration.

## Test/build signals
TableGen generation and plugin build validate syntax. Runtime signals include `settings show plugin.process.gdb-remote.*`, tests that alter packet timeout/delay, and gdb-remote module/register-discovery tests.
