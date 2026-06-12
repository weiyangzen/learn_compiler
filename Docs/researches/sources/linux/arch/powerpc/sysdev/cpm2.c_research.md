# Research: sources/linux/arch/powerpc/sysdev/cpm2.c

## Purpose
Provides global support routines for the CPM2 communication processor: IMMR mapping/reset, serialized CPM command submission, baud-rate generator programming, clock mux setup, and pin configuration.

## Important APIs/Data Structures
Global exported state is `cpm2_immr`; the file also initializes `cpmp` as the CPM register pointer. Exported functions are `cpm_command()`, `__cpm2_setbrg()`, and `cpm2_immr`. Additional init helpers are `cpm2_reset()`, `cpm2_clk_setup()`, `cpm2_smc_clk_setup()`, and `cpm2_set_pin()`. The local `struct cpm2_ioports` models per-port GPIO/pinmux registers.

## Control Flow
`cpm2_reset()` maps the IMMR/CPM register space and issues a CPM reset unless early debug intentionally preserves state. `cpm_command()` serializes command register updates with a spinlock and busy-waits for the command flag to clear. Clock setup helpers translate abstract targets and clock sources through hard-coded maps into CPM mux register bitfields. `cpm2_set_pin()` programs direction, GPIO-vs-peripheral, secondary-function, and open-drain bits for a selected port/pin.

## Dependencies
Depends on Freescale IMMR accessors (`get_immrbase()`), CPM2 register definitions from `asm/cpm2.h`, endian MMIO helpers, and board configuration such as `CONFIG_PPC_85xx` or early-debug options.

## Integration Points
Consumed by CPM2 serial/network/peripheral drivers that need global CPM command service, BRG setup, pinmux programming, or the shared IMMR mapping.

## Risks
The clock maps are hard-coded tables, so unsupported source/target combinations fail only at runtime. `cpm_command()` busy-waits with a fixed iteration count and reports generic I/O error on timeout. `cpm2_set_pin()` writes shared port registers directly, so competing users can conflict if higher-level ownership is unclear.

## Test/Build Signals
Build success requires the CPM2 register headers and FSL SoC helpers. Runtime signals include a successfully mapped `cpm2_immr`, working CPM command submission, correctly clocked peripherals, and expected pinmux behavior. Timeout logs from `cpm_command()` are the clearest failure signal.
