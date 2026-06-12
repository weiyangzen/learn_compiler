# Research: sources/linux/drivers/soc/renesas/rcar-rst.c

## Purpose
Initializes R-Car/RZ reset-controller support for reading mode pins, enabling watchdog reset behavior on selected SoCs, and programming the realtime-core boot address on supported Gen3 systems.

## Important APIs/Data Structures
- `struct rst_config` contains the mode-monitor register offset plus optional configure and remoteproc boot-address callbacks.
- `rcar_rst_matches[]` maps many reset-controller compatible strings to Gen1/Gen2/Gen3/Gen4/V3U configs.
- `rcar_rst_read_mode_pins()` lazily initializes the controller and returns the saved mode register value.
- `rcar_rst_set_rproc_boot_addr()` exports realtime-core boot-address programming through a SoC-specific callback.

## Control Flow
`rcar_rst_init()` finds a matching DT node, maps its registers, stores global base state, saves the mode pins from the configured offset, installs the optional remoteproc boot callback, and runs optional SoC-specific configuration such as enabling watchdog reset. Public callers lazily trigger initialization if the base has not been mapped. Gen3 boot-address programming validates 256 KiB alignment through `CR7BAR_MASK`, writes CR7BAR, then writes CR7BAR with enable bit.

## Dependencies
Uses OF matching/address mapping, MMIO accessors, exported GPL symbols, and public `linux/soc/renesas/rcar-rst.h`.

## Integration Points
- DT compatibles include RZ/G1/G2 and R-Car Gen1-Gen4 reset nodes.
- Clock/SoC initialization code calls `rcar_rst_read_mode_pins()` to consume latched mode pins.
- Remoteproc support can call `rcar_rst_set_rproc_boot_addr()` for ARM realtime cores.

## Risks
Global singleton state means only the first matching reset node is used. The function pointer for remoteproc boot address is absent on unsupported configs and returns `-EIO`. Misconfigured mode register offsets can mix CPG bits with mode pins on Gen4-style configs.

## Test/Build Signals
Build with `CONFIG_RST_RCAR`. Runtime validation includes successful mode-pin reads, expected watchdog reset configuration on Gen2/V3U, and remoteproc boot-address acceptance only for aligned Gen3 addresses.
