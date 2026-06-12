# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_hif_dpmaif.c

## Purpose
Implements the high-level T7xx DPMAIF data-plane controller. It owns DPMAIF software resource allocation, PCIe interrupt registration, modem state transitions, PM callbacks, hardware start/stop, and lifecycle entry points for the network layer.

## Important APIs/Data Structures
Public APIs are `t7xx_dpmaif_hif_init`, `t7xx_dpmaif_hif_exit`, `t7xx_dpmaif_md_state_callback`, `t7xx_ring_buf_get_next_wr_idx`, and `t7xx_ring_buf_rd_wr_count`. It uses `struct dpmaif_ctrl`, `struct dpmaif_rx_queue`, `struct dpmaif_tx_queue`, `struct dpmaif_isr_para`, `struct dpmaif_hw_params`, and `struct dpmaif_callbacks`.

## Control Flow
HIF init allocates `dpmaif_ctrl`, registers a PM entity, registers DPMAIF PCI interrupts, disables them, and allocates RX/TX software resources including BAT tables, RX queues, TX queues, TX thread, and BAT release workqueue. Modem state `MD_STATE_WAITING_FOR_HS1` starts DPMAIF: RX/TX queues are marked started, BAT/FRG buffers are allocated, hardware parameters are filled, `t7xx_dpmaif_hw_init` programs registers, initial BAT/FRG credits are sent, interrupts are cleared/enabled, state becomes power-on, and TX waiters are woken. Exception/stopped states stop software, clear queues, and mark power-off. IRQ threads decode hardware interrupts and dispatch UL done to TX handling or DL done/errors to RX handling and unmask routines.

## Dependencies
Depends on low-level DPMAIF hardware APIs, RX and TX HIF helpers, T7xx PCIe MAC interrupt registration, PCI PM entity framework, modem state monitor, workqueues, and wait queues.

## Integration Points
Called by T7xx modem/network code to initialize the data path and receive modem state callbacks. Network code supplies `dpmaif_callbacks` for RX SKB delivery and TX state notifications.

## Risks
Start error cleanup frees shared BAT objects through `t7xx_dpmaif_bat_free` after initial allocation paths; reference counts must be correct to avoid leaks or premature frees. `t7xx_dpmaif_stop_hw` is not called from normal `t7xx_dpmaif_stop`, only from suspend/waiting-to-stop paths. Interrupt handling logs and unmasks several error types but may not recover from persistent malformed hardware state. Ring helper correctness is foundational for all DPMAIF queues.

## Test/Build Signals
Builds with all DPMAIF RX/TX files. Tests should cover HIF init failure unwinding, modem HS1 start, exception and stopped transitions, suspend/resume, Q0/Q1 interrupt mapping, TX wake on start, BAT allocation failures, and interrupt error unmask behavior.
