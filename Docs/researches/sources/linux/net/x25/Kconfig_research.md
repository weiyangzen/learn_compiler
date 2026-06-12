# Research: sources/linux/net/x25/Kconfig

## Purpose

`Kconfig` defines the `CONFIG_X25` option for the Linux CCITT X.25 Packet Layer. It controls whether the protocol is built into the kernel, built as the `x25` module, or omitted.

## Important APIs/Data Structures

- `config X25` is a tristate option named "CCITT X.25 Packet Layer".
- The help text documents that the option builds the Packet Layer Protocol and points users to X.25 and X.25 interface documentation.

## Control Flow

Kconfig evaluation exposes the option to kernel configuration tools. When enabled, the Makefile builds the X.25 object list; when set to module, the resulting module name is `x25`.

## Dependencies

The option has no explicit dependency in this file, but the help text calls out related LAPB and LAPB-over-Ethernet support needed for practical lower-layer operation.

## Integration Points

`sources/linux/net/x25/Makefile` consumes `CONFIG_X25` through `obj-$(CONFIG_X25) += x25.o`. The compiled code registers `AF_X25`, packet reception for `ETH_P_X25`, sysctl entries, proc entries, and netdevice notifiers.

## Risks

The lack of explicit Kconfig dependencies means users can enable the packet layer without a useful lower data-link implementation. Documentation and runtime route/device validation must guide correct deployment.

## Test/Build Signals

Configuration tests should verify `CONFIG_X25=y`, `m`, and `n` builds. Module builds should produce `x25.ko`; built-in builds should include the AF_X25 registration path.
