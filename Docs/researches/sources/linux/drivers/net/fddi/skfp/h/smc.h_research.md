# Research: sources/linux/drivers/net/fddi/skfp/h/smc.h

## Purpose
This header assembles the SKFP station-management context. It includes required protocol, MIB, target hardware, target OS, and optional ESS/SBA headers, then defines `struct s_smc`, the central object shared by SMT, CMT, hardware, and OS-specific code.

## Important APIs/Data Structures
Important local structures include `struct event_queue`, `struct s_queue`, `struct s_ecm`, `struct s_rmt`, `struct s_cfm`, optional concentrator CEM/path structures, `struct s_pcm`, `struct s_phy`, `struct s_timer`, `struct s_srf`, `struct s_srf_evc`, `struct smt_values`, and `struct smt_config`.

`struct s_smc` embeds OS state, hardware state, configuration constants, SMT variables, ECM/RMT/CFM/PCM/PHY state, event queue, timer state, SRF state, the full `struct fddi_mib`, optional SBA/ESS state, and optional debug state. The header also declares common initialization, interrupt, board, and MAC functions.

## Control Flow
The header has no executable flow, but the layout defines how all modules communicate. A comment notes that `os` and `hw` must be first and that fields beyond `hw` are zeroed by SMT default reset logic, making field order semantically important.

## Dependencies
It expects `types.h` and `fddi.h` before inclusion. Depending on configuration, it includes `osdef1st.h`, `oemdef.h`, `smt.h`, `cmtdef.h`, `fddimib.h`, `targethw.h`, `targetos.h`, and `sba.h`. PCI builds force `SUPERNET_3` and `TAG_MODE`.

## Integration Points
Every assigned C file takes `struct s_smc *smc` as its primary context. CFM uses `smc->mib`, `smc->y`, and `smc->r`; ECM uses `smc->e`, timers, MIB flags, and config timers; ESS uses `smc->ess` and MIB allocation fields; FORMAC uses `smc->hw.fp`, `smc->hw.mac_ct`, and MAC MIB fields; board code initializes `smc->hw`, `smc->s`, and port metadata.

## Risks
Because `struct s_smc` is global driver state, layout and feature macros must remain consistent across every translation unit. Direct field access is widespread, so invariants are informal and easy to violate. Zeroing everything beyond `hw` can unintentionally reset state if new persistent fields are placed after it. `NUMPHYS`, ESS, SBA, DEBUG, and concentrator macros all change structure size and members.

## Test/Build Signals
Build should cover default PCI tag-mode ESS configuration and any optional SBA/concentrator/debug variants. Runtime validation should exercise initialization order, default reset zeroing, event queue operation, timer queues, per-PHY state updates, MIB embedding, ESS state access, and board/hardware state lifetime.
