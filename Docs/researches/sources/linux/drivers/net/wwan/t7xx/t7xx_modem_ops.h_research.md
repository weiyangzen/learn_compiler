# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_modem_ops.h

## Purpose
This header defines the modem-level data structures and public lifecycle APIs for the t7xx WWAN driver. It is the shared contract for modem initialization, reset, exception handling, and FSM event notification.

## Important APIs/data structures
`enum hif_ex_stage` names the hardware-interface exception handshake stages. `struct mtk_runtime_feature` describes variable-length runtime feature data. `struct t7xx_sys_info` tracks readiness, active handshake state, feature support array, and control port for a modem/AP core. `struct t7xx_modem` aggregates CLDMA controllers, core info, workqueues, FSM control, port proxy, exception state, and locks. Public APIs expose modem init/exit/reset, exception handshake, event notification, RGU IRQ clear, PCI reset, and MHCCIF ISR processing.

## Control flow
The header defines the state containers used by `t7xx_modem_ops.c` and `t7xx_state_monitor.c`. FSM events call `t7xx_md_event_notify`; PCI probe calls `t7xx_md_init`; reset and exception paths call the reset/handshake helpers.

## Dependencies
It includes spinlock/workqueue/types plus CLDMA and PCI headers. It forward-relies on `struct t7xx_fsm_ctl`, `struct port_proxy`, and `struct t7xx_port` definitions from other t7xx headers.

## Integration points
`struct t7xx_pci_dev` stores a pointer to `struct t7xx_modem`; CLDMA, port proxy, netdev, MHCCIF, and state monitor all share this modem object.

## Risks
Because this header defines cross-subsystem ownership, changes to `struct t7xx_modem` affect initialization, teardown, interrupts, and workqueue lifetime. `FEATURE_COUNT` and feature array layout must match the modem runtime handshake protocol.

## Test/build signals
Build coverage should include all t7xx files using modem structures. Runtime signals include successful feature handshake, exception recovery, and clean modem exit without workqueue or CLDMA teardown races.
