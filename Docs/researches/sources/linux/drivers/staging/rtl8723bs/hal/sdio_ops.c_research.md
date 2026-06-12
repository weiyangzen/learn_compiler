# Research: sources/linux/drivers/staging/rtl8723bs/hal/sdio_ops.c

## Purpose
This file implements RTL8723BS SDIO bus operations, local-register access, interrupt handling, RX FIFO reads, TX port writes, and TX buffer status queries. It adapts generic Realtek IO operations to SDIO CMD52/CMD53 addressing and power-state constraints.

## Important APIs and Data Structures
Public APIs include `sdio_set_intf_ops()`, `sdio_local_read()`, `sdio_local_write()`, `SdioLocalCmd52Read1Byte()`, `SdioLocalCmd52Write1Byte()`, `InitInterrupt8723BSdio()`, `InitSysInterrupt8723BSdio()`, `EnableInterrupt8723BSdio()`, `DisableInterrupt8723BSdio()`, `CheckIPSStatus()`, `sd_int_dpc()`, `sd_int_hdl()`, `HalQueryTxBufferStatus8723BSdio()`, and `HalQueryTxOQTBufferStatus8723BSdio()`. Internal helpers translate pseudo-addresses to SDIO function addresses, perform aligned reads/writes, read/write ports, fetch interrupts, and read RX FIFO data into `recv_buf` objects.

## Control Flow
Address conversion maps high pseudo-address bits to SDIO local, WLAN IO, TX HI/MID/LOW, or RX FIFO device IDs, then forms the function address with a 13-bit device selector. Register reads/writes use CMD52 for low IO registers, when MAC power is off, or when firmware is in power save; otherwise they use CMD53 and handle unaligned accesses with temporary buffers. Read-port builds an RX FIFO address using `SdioRxFIFOCnt`, rounds transfer size to block length, and reads the FIFO. Write-port rounds the buffer length, encodes the TX FIFO port and length, writes `xmitbuf->pdata`, and completes the transmit submit context. Interrupt handling reads HISR bytes according to the active mask, clears clearable bits, then services free-page availability, CPWM, TX error, C2H command, and RX request events. RX request handling reads the requested length, pulls data from RX FIFO, enqueues the buffer, and schedules the receive tasklet until no more RX requests remain.

## Dependencies
The file depends on `drv_types.h`, `rtl8723b_hal.h`, SDIO constants from `hal_com_reg.h`, `struct sdio_data` from `drv_types_sdio.h`, `struct hal_com_data` from `hal_data.h`, low-level SDIO helpers such as `sd_read`, `sd_write`, `sd_cmd52_read`, and `_sd_read`, plus receive, transmit, power, C2H, and work-item infrastructure.

## Integration Points
`sdio_set_intf_ops()` installs these functions into `struct _io_ops` so generic `rtw_read*`, `rtw_write*`, and port IO calls reach SDIO. `sd_int_hdl()` is the interrupt entry used by the SDIO host glue. RX FIFO buffers feed `rtl8723bs_recv.c`; TX free-page and OQT status feed `rtl8723bs_xmit.c`; interrupt masks are initialized by `sdio_halinit.c`.

## Risks
Power-state selection between CMD52 and CMD53 is critical; using CMD53 when MAC power is off or firmware is in power save can fail. Unaligned accesses allocate temporary buffers in atomic contexts. RX FIFO allocation failures can leak pressure if not recovered; one path returns NULL after allocating an SKB failure without requeueing the `recv_buf`. Interrupt clear masks must not clear unhandled status. This snapshot has a duplicated `struct intf_hdl *intfhdl` declaration in `sdio_local_cmd53_read4byte()`, a compile-risk signal.

## Test and Build Signals
Build signals include no duplicate declarations, all SDIO helper functions available, and `_io_ops` fields matching these signatures. Runtime signals include successful register IO in both power-on and low-power states, RX request interrupts delivering buffers, C2H events handled, CPWM events waking power work, TX free-page interrupts completing xmit waiters, and correct free-page/OQT values after initialization and traffic.
