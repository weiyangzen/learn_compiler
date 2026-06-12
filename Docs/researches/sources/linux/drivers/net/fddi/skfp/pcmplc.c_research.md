# Research: sources/linux/drivers/net/fddi/skfp/pcmplc.c

## Purpose

`pcmplc.c` implements the FDDI Physical Connection Management state machine and the PLC/PLCS hardware control layer. It initializes PHY MIB state, programs PLC registers, drives PCM signaling through the hardware, monitors link errors, decodes PLC interrupts, and exposes port status helpers to SMT, CFM, ECM, and diagnostic code.

## Important APIs/Data Structures

Important public functions include:

- `pcm_init()` initializes every PHY, derives port type and PMD class, resets PCM/LEM/PLC state, and programs each PLC.
- `init_plc()` remains as a compatibility dummy; real work is in `real_init_plc()`.
- `sm_pm_get_ls()` maps current PLC line-state bits to PCM line-state constants.
- `plc_config_mux()` controls remote-loop mux behavior for DAS wrap modes.
- `pcm()` is the dispatcher-facing PCM state machine entry point.
- `sm_lem_evaluate()` periodically evaluates link error monitor counters.
- `pcm_status_twisted()`, `pcm_status_state()`, and `pcm_rooted_station()` expose topology/status summaries.
- `plc_irq()` handles PLC interrupt event bits and queues PCM/ECM events.

Static helpers include `pcm_fsm()`, `pc_rcode_actions()`, `pc_tcode_actions()`, `plc_init()`, `plc_go_state()`, `plc_send_bits()`, `sm_ph_lem_start()`, `sm_ph_lem_stop()`, `lem_evaluate()`, and `lem_check_lct()`.

Key state lives in `struct s_phy`, `struct fddi_mib_p`, `struct s_plc`, and `struct lem_counter`. The PCM states are `PC0_OFF`, `PC1_BREAK`, `PC2_TRACE`, `PC3_CONNECT`, `PC4_NEXT`, `PC5_SIGNAL`, `PC6_JOIN`, `PC7_VERIFY`, `PC8_ACTIVE`, and `PC9_MAINT`.

## Control Flow

`pcm_init()` loops over `NUMPHYS`, initializes per-port MIB values, assigns port types based on SAS/DAS/NAC mode, derives PMD class from `phy->pmd_type`, sets requested path masks, clears flags, initializes LEM state, and calls `real_init_plc()`. `plc_init()` forces the PLC to stop/offline, configures PLCS scrambler control based on PMD type, writes PLC timer registers, clears pending PLC events, enables the non-active interrupt mask, and optionally marks SAS class-S behavior.

`pcm()` repeatedly calls `pcm_fsm()` until state stabilizes. It also fakes `fddiPORTPCMStateX` as CONNECT when hardware is in SIGNAL, raises path-change notifications when entering or leaving ACTIVE, and emits optional SNMP traps.

`pcm_fsm()` first handles general commands such as `PC_STOP`, `PC_START`, `PC_DISABLE`, and `PC_TIMEOUT_LCT`. State actions then program PLC registers and queue CFM events. BREAK prepares initial transmit bits and starts the PLC, SIGNAL sequences PCM bit exchange, LCT, join signaling, and LCT failure handling, JOIN asserts `PL_PC_JOIN`, ACTIVE starts long-running LEM and enables active interrupt masks, TRACE commands hardware trace, and MAINT forces a configured line state.

`plc_irq()` decodes PLC event bits. It counts elasticity, PHY invalid, violation symbol, mini counter, and link-error events. It queues PCM `PC_SIGNAL`, `PC_JOIN`, or `PC_START` events, queues ECM trace/path-test events, and handles Supernet III continuous elasticity error by masking the event, disconnecting, logging, and requesting reset indication.

## Dependencies

This file includes `h/types.h`, `h/fddi.h`, `h/smc.h`, `h/supern_2.h`, and `h/smtstate.h`. It depends heavily on PLC register definitions, PCM/line-state constants, timer constants, and interrupt masks from `supern_2.h`.

It calls state-machine and management functions from other SKFP modules: `queue_event()`, `smt_timer_start()`, `smt_timer_stop()`, `all_selection_criteria()`, `smt_srf_event()`, `smt_ler_alarm_check()`, `smt_port_off_event()`, `drv_reset_indication()`, `pcm_state_change()`, and CFM/ECM event consumers through the queue.

## Integration Points

PCM integrates directly with:

- `queue.c`, which dispatches `EVENT_PCM + np` events into `pcm()`.
- `hwmtm.c`, whose ISR calls PLC interrupt wrappers that lead to `plc_irq()`.
- CFM, through `CF_JOIN + np` events whenever PCM join/loop state changes.
- ECM, through trace propagation, path test, disconnect, and reconnect events.
- PMF, which exposes port MIB values updated here.
- RMT and MAC control indirectly, because ACTIVE port state determines ring connectivity.

## Risks

The PCM signaling sequence is tightly coupled to PLC hardware behavior and errata. Ordering of `PL_XMIT_VECTOR`, `PL_VECTOR_LEN`, `PL_PCM_START`, and follow-up `plc_send_bits()` differs by PLC revision and must not be casually reordered.

Link error monitor thresholds and LCT results influence whether a port restarts, withholds, joins, or goes active. Bad threshold handling can cause connection flapping or acceptance of bad links.

The file contains compile-time branches for `SUPERNET_3`, `MOT_ELM`, `CONCENTRATOR`, `SLIM_SMT`, `SMT_EXT_CUTOFF`, and `FDDI_MIB`; behavior must be reviewed under the active build configuration.

`plc_irq()` returns immediately after `PL_PCM_BREAK`, so any simultaneous event bits after that are intentionally skipped. Changing this could alter restart behavior.

## Test/Build Signals

Build signals include successful compilation for SAS/DAS and active Supernet III PCI settings, plus no missing state/event constants from `smtstate.h`.

Runtime validation should cover PCM start/stop/disable/maintain commands, active link establishment, LCT short/medium/long/extended paths, twisted connection detection, line-state reads, link-error cutoff behavior, trace propagation, PLC break reasons, and continuous elasticity-error handling.
