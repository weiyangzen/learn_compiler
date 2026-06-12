# Research: sources/llvm-project/lldb/source/Plugins/Platform/QemuUser/PlatformQemuUserProperties.td

## Purpose
Defines configurable settings for the QEMU user-mode platform plugin.

## Important APIs/data structures
Declares global properties under `platform.plugin.qemu-user`: `architecture`, `emulator-path`, `emulator-args`, `emulator-env-vars`, and `target-env-vars`.

## Control flow
LLDB TableGen converts these definitions into property descriptors, enum indices, and JSON. `PlatformQemuUser.cpp` indexes the generated properties through `PluginProperties`.

## Dependencies
Includes LLDB `PropertiesBase.td` and relies on CMake TableGen targets in the same directory.

## Integration points
Controls emulator selection, extra emulator arguments, environment for QEMU itself, and environment projected into the emulated target.

## Risks
Dictionary environment settings affect launch semantics and can interact subtly with host environment forwarding. The emulator path default derives from architecture when unset.

## Test/build signals
Validate generated `.inc` files, JSON metadata, `settings set/show platform.plugin.qemu-user.*`, and launch behavior under each property.
