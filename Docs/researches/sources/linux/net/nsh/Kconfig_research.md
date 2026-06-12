# Research: sources/linux/net/nsh/Kconfig

## Purpose
This Kconfig file defines the build-time switch for Linux Network Service Header support. It introduces `NET_NSH`, a tristate option for NSH protocol support used for service function chaining and currently described as supporting MD type 1 with Open vSwitch.

## Important APIs and Data Structures
- `menuconfig NET_NSH` is the sole configuration symbol in this file.
- The symbol is `tristate`, defaults to `n`, and exposes the prompt `Network Service Header (NSH) protocol`.
- The help text identifies the protocol area and its current Open vSwitch integration.

## Control Flow
Kconfig selection decides whether `sources/linux/net/nsh/Makefile` builds `nsh.o`. When `NET_NSH=y`, NSH code is built into the kernel; when `NET_NSH=m`, it is built as a module; when disabled, NSH push/pop and offload support are unavailable.

## Dependencies
This option has no explicit dependencies in this file. In the listed source set, Open vSwitch selects `NET_NSH` from `sources/linux/net/openvswitch/Kconfig`, making OVS action support for NSH able to rely on the NSH helper module.

## Integration Points
The symbol gates compilation of `nsh.c` through the NSH Makefile. Open vSwitch action code calls NSH helpers such as `nsh_push()` and `nsh_pop()`, and the OVS Kconfig selects this symbol when OVS is enabled.

## Risks
Because `NET_NSH` has no dependencies of its own, any API requirements must be satisfied by the code and by selectors such as Open vSwitch. The help text says only MD type 1 is supported, so users expecting complete NSH metadata type coverage may overestimate functionality.

## Test and Build Signals
Build signals are visible by configuring `CONFIG_NET_NSH` as built-in or module and confirming `nsh.o` is produced. Integration signals include successful OVS builds with `select NET_NSH` and runtime ability to execute OVS NSH push/pop actions.
