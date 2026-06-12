# Research: sources/llvm-project/lldb/source/Plugins/Platform/QemuUser/PlatformQemuUser.cpp

## Purpose
Implements a platform that launches target binaries under QEMU user-mode and connects LLDB through QEMU's GDB stub.

## Important APIs/data structures
Defines generated property access through `PluginProperties`, plugin lifecycle and debugger setting registration, supported architecture derivation, environment computation, `DebugProcess`, and target `GetEnvironment`.

## Control flow
The plugin is only instantiated when forced. Supported architecture is built from the host triple with its arch replaced by the configured `architecture`. `DebugProcess` resolves the emulator path or constructs `qemu-<arch>`, creates a unique Unix socket, rewrites launch arguments to run QEMU with `-g`, merges emulator and target environments through `QEMU_SET_ENV`/`QEMU_UNSET_ENV`, launches the emulator as a host process, creates a `ProcessGDBRemote`, and connects to the Unix socket.

## Dependencies
Depends on generated property includes, `ProcessGDBRemote`, `PluginManager`, `FileSystem`, `HostInfo`, `Host`, `ProcessLaunchInfo`, listeners, and LLDB logging.

## Integration points
Settings under `platform.plugin.qemu-user` control emulator path, arch, args, emulator environment, and target environment. The resulting debug process uses the `gdb-remote` process plugin.

## Risks
Socket creation is race-resistant but still depends on temp directory behavior. Environment translation must avoid leaking QEMU control variables to the target. Attach and process enumeration are unsupported.

## Test/build signals
Validate setting registration, emulator path resolution, generated command line, Unix-socket connection, target env mapping, `QEMU_LD_PREFIX` from SDK root, and error paths when launch or remote connection fails.
