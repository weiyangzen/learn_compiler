# Research: sources/linux/arch/mips/include/asm/sibyte/bcm1480_scd.h

## Purpose
This header describes BCM1480-specific System Control and Debug (SCD) register fields. It is a delta layer over the SB1250 SCD definitions and covers system configuration, watchdog behavior, performance counters, bus-watcher state, address traps, and trace control.

## Important APIs/Data Structures
Key exported field groups are:
- Part identifiers such as `K_SYS_PART_BCM1480`, `K_SYS_PART_BCM1280`, and related derivatives.
- `M_BCM1480_SYS_*` and `V_BCM1480_SYS_*` fields for the BCM1480 system configuration register, including boot mode, PCI host/arbiter mode, endianness, node ID, CC-NUMA enable, CPU reset/disable bits, and reset causes.
- `M_BCM1480_SCD_WDOG_*` watchdog configuration fields, especially reset-target selection.
- `S_SPC_CFG_SRC4` through `S_SPC_CFG_SRC7` and BCM1480-specific performance-counter control bits.
- Later address-trap, bus-agent, trace-sequence, and trace-configuration constants.

Like the other SiByte headers, the data model is macro-defined register layout rather than C structs.

## Control Flow
The file has two layers of control flow:
1. Compile-time layering: it includes `sb1250_scd.h` first, then adds or replaces BCM1480-specific pieces.
2. Implied runtime sequencing: software typically reads identification/manufacturing state, configures system-control bits, programs watchdog behavior, enables performance counting or tracing, and inspects bus-watcher/address-trap outputs during fault handling.

The comment blocks document which SCD tables are unchanged from SB1250 and which are wholly new. `SIBYTE_HDR_FEATURE_CHIP(1480)` is used for BCM1480-only performance counter control symbols.

## Dependencies
Direct includes are:
- `asm/sibyte/sb1250_defs.h`
- `asm/sibyte/sb1250_scd.h`

The file depends on the common bitfield helpers and on the SB1250 SCD namespace remaining available as the compatibility baseline.

## Integration Points
This header integrates with:
- Common revision/type handling exposed via `sb1250.h` externs such as `soc_type` and `soc_pass`.
- SCD register addresses from the BCM1480 register map.
- Interrupt and diagnostics code, especially around watchdog reset targets, address traps, and trace/bus-watcher capture.

The comments also point readers to the separate interrupt-mapper header for interrupt-related registers, so consumers are expected to combine multiple low-level headers when programming the full SCD subsystem.

## Risks
- System configuration bits here are global and invasive. Mistakes can reset CPUs, alter boot interpretation, or change coherency/endian behavior.
- BCM1480-specific fields coexist with SB1250 compatibility symbols, so cross-family code must be explicit about which namespace it is using.
- Trace and address-trap fields are debugging-oriented and easy to misprogram because the semantic meaning lives mostly in comments and external manuals.
- Watchdog reset-type encodings are nontrivial, including a comment noting special interpretation for the full-reset value.

## Test/Build Signals
Relevant signals are:
- Compile coverage for code that targets BCM1480 specifically while still including the shared SB1250 SCD layer.
- No undefined references when `SIBYTE_HDR_FEATURE_CHIP(1480)` is toggled.
- Bring-up or diagnostic code successfully reading part IDs, configuring watchdog modes, and compiling trace/bus-watcher paths without conditional mismatches.

Since the file is declarative, confidence mostly comes from consumer code paths that exercise the symbols consistently.
