# Research: sources/linux/drivers/soc/ti/wkup_m3_ipc.c

## Purpose
Implements IPC between the ARM host and AM33xx/AM43xx wakeup M3 remote processor, providing low-power command programming, firmware boot synchronization, wake-source/status reporting, optional voltage scaling data upload, and a global handle for PM code.

## Important APIs/Data Structures
Exported APIs are `wkup_m3_ipc_get` and `wkup_m3_ipc_put`; operational callbacks are stored in `struct wkup_m3_ipc_ops`. Internal state uses `struct wkup_m3_ipc`, IPC register constants, M3 state constants, `wakeups[]`, mailbox client/channel state, remoteproc handles, completions, and optional debugfs fields.

## Control Flow
Probe maps IPC registers, requests the TXEV IRQ, opens the mailbox channel, resolves and gets the M3 remoteproc phandle, fills configuration from DT, starts a kernel thread to boot remoteproc, and creates debugfs. The IRQ handler acknowledges TXEV, transitions state after reset/low-power/reset messages, reads firmware version, initializes optional voltage-scale firmware data, and completes waiters. PM clients program IPC registers through ops, ping the M3 by mailbox, wait for completion for sleep/reset paths, and read status or wake-source registers after resume.

## Dependencies
Depends on remoteproc, mailbox, IRQs, firmware loading, OF properties `ti,rproc`, optional `ti,vtt-gpio-pin`, `ti,set-io-isolation`, and optional `firmware-name`, plus debugfs when enabled.

## Integration Points
`pm33xx.c` obtains this handle and uses its ops to set memory type, resume address, low-power state, finish low power, request PM status, and get wake source. The remote M3 firmware consumes IPC registers and optional auxiliary voltage-scaling data copied into M3 DMEM.

## Risks
The driver uses a singleton `m3_ipc_state`, so consumers must handle `NULL` until the boot thread completes. Mailbox ping timeouts place the state into unknown and break later PM operations. Optional voltage scaling firmware is loaded asynchronously, so deep-sleep commands may use default offsets if unavailable. Remove assumes global state is valid.

## Test/Build Signals
Build with AMx3 wakeup M3 IPC, remoteproc, mailbox, firmware loader, and suspend support. Runtime signals include CM3 firmware version logs, successful mailbox ping completions, `wkup_m3_ipc_get()` returning a handle to PM code, correct wake-source strings after suspend, and debugfs `wkup_m3_ipc/enable_late_halt` when debugfs is enabled.
