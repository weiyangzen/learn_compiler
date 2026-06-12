# Research: sources/linux/drivers/net/fddi/skfp/smtinit.c

## Purpose

This file coordinates full SMT subsystem startup for a SysKonnect FDDI adapter. It ties together MIB port pointers, OEM policy tweaks, the hardware driver, event/timer packages, SMT frame handling, and the PCM/ECM/CFM/RMT state machines.

## Important APIs/Data Structures

- `init_smt(struct s_smc *smc, const u_char *mac_addr)` is the central startup routine called when the adapter is opened.
- `set_oem_spec_val` applies OEM-specific policy changes before the lower layers go live.
- `struct s_smc` contains the shared MIB, port (`smc->y[]`) state, SMT state, and hardware/OS state consumed by every initialized subsystem.
- Optional global `struct smt_debug debug` is reset for debug builds.

## Control Flow

- Debug category flags are cleared in debug builds.
- Each PHY's `smc->y[p].mib` pointer is bound to the corresponding `smc->mib.p[p]` entry.
- OEM-specific values are applied, MAC operational values are recomputed, the hardware driver is initialized through `init_fddi_driver`, and `smt_fixup_mib` updates counts that depend on attachment type.
- Event queues, event condition records, timers, and the SMT frame agent are initialized.
- PCM, ECM, CFM, and RMT state machines are initialized and then kicked once in a defined order, followed by the SMT agent task and PNMI initialization.

## Dependencies

- Definitions from `h/types.h`, `h/fddi.h`, and `h/smc.h`.
- Hardware initialization through `init_fddi_driver`.
- SMT defaults and helpers from `smtdef.c`, event/timer helpers, SMT agent functions, and state-machine initializers.
- Optional `MULT_OEM`, `DEBUG`, `SLIM_SMT`, `SBA`, and `ESS` build paths.

## Integration Points

- `skfddi.c` calls `init_smt` from `skfp_open` after IRQ registration and before `smt_online`.
- `smtdef.c` must already have established default MIB values; this file finalizes pointer relationships and hardware-dependent values.
- `srf.c` is reached through `smt_init_evc` when full SMT is built.
- PCM/ECM/CFM/RMT modules start from this file's ordered initialization sequence.

## Risks

- Startup order is significant: hardware and MIB fixups must happen before state machines rely on attachment type, ports, and MAC timing.
- OEM policy logic is minimal but global; a wrong OEM ID can alter station connection policy.
- Optional modules are hidden behind compile-time conditions, so missing initialization may only surface for specific builds.
- The function assumes `smt_reset_defaults` has already prepared the MIB and that the hardware context can be initialized with the provided MAC address.

## Test/Build Signals

- Build signal: all subsystem init functions (`ev_init`, `smt_timer_init`, `pcm_init`, `ecm_init`, `cfm_init`, `rmt_init`, and optional PNMI/SRF pieces) must link.
- Runtime signal: `skfp_open` should progress through SMT initialization, state-machine kicks, and queue start without reset indication.
- Behavioral signal: ports should have valid MIB pointers, station policy should reflect OEM rules, and SIF/NIF frames should contain hardware-derived station identity.
- Failure signal: null port MIB pointers, state machines stuck in initial states, or immediate ECM/RMT errors indicate initialization-order problems.
