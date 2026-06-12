# Research: sources/linux/drivers/pmdomain/renesas/rcar-gen4-sysc.h

## Purpose
This header defines the data contract for Renesas R-Car Gen4 SYSC power-domain tables consumed by `rcar-gen4-sysc.c`.

## Important APIs/Data Structures
It defines flags `PD_CPU`, `PD_SCU`, `PD_NO_CR`, aliases `PD_CPU_NOCR` and `PD_ALWAYS_ON`, `struct rcar_gen4_sysc_area` with name, PDR index, parent ID, and flags, and `struct rcar_gen4_sysc_info` with an area array and count.

## Control Flow
The header contains no executable logic. Gen4 SoC files use it to build table data; the shared Gen4 driver consumes the exported info symbols during postcore initialization.

## Dependencies
The header depends on Linux integer and bit types. Numeric PDR IDs come from SoC-specific dt-binding headers included in each table file.

## Integration Points
The exported declarations for `r8a779a0_sysc_info`, `r8a779f0_sysc_info`, `r8a779g0_sysc_info`, and `r8a779h0_sysc_info` are referenced by the Gen4 OF match table. Device-tree provider indices must match PDR IDs.

## Risks
The PDR-based contract is simpler than older R-Car SYSC but still fragile: changing flag semantics or parent IDs can make CPU/SCU domains switchable when they should be protected, or break child ordering.

## Test/Build Signals
Compile each `CONFIG_SYSC_R8A779*` Gen4 option with `CONFIG_SYSC_RCAR_GEN4`. Warnings in table initializers or OF provider index failures indicate mismatches between bindings, tables, and the shared driver.
