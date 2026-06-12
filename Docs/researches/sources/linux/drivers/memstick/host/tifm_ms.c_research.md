# Research: sources/linux/drivers/memstick/host/tifm_ms.c

## Purpose
`tifm_ms.c` implements a MemoryStick host driver for TI FlashMedia sockets. It connects the TIFM socket event model to the memstick core, issues TPC commands through socket registers, supports DMA or FIFO PIO data movement, and handles card/data interrupts and timeout ejection.

## Important APIs and Data Structures
- Module parameter `no_dma` disables DMA use.
- `struct tifm_ms` stores the TIFM device, timeout timer, current request, tasklet, mode mask, transfer position, timeout value, eject/use-DMA flags, command flags, and FIFO packing state.
- Hardware flags `CMD_READY`, `FIFO_READY`, and `CARD_INT` track completion requirements.
- Data helpers `tifm_ms_read_data()`, `tifm_ms_write_data()`, and `tifm_ms_transfer_data()` move bytes between request buffers and the socket FIFO.
- Request functions are `tifm_ms_submit_req()`, `tifm_ms_req_tasklet()`, `tifm_ms_issue_cmd()`, `tifm_ms_complete_cmd()`, and `tifm_ms_check_status()`.
- Socket event handlers are `tifm_ms_data_event()` and `tifm_ms_card_event()`.

## Control Flow
Probe verifies the socket is occupied, allocates a memstick host, stores it in TIFM driver data, initializes timer and tasklet, assigns host callbacks and TIFM event hooks, advertises 4-bit capability when the socket supports MS PIF, and registers the host.

Request submission schedules a tasklet. The tasklet pulls requests with `memstick_next_req()`, or if ejecting, drains them with timeout errors. `tifm_ms_issue_cmd()` chooses DMA for long-data power-of-two transfers unless disabled; otherwise it configures FIFO PIO. It programs FIFO controls, DMA mapping/registers when needed, starts a timeout timer, turns on the LED, sets MS system control bits, and writes the TPC command.

Data events mark FIFO readiness after DMA completion or after PIO drains/fills the FIFO. Card events translate timeout and CRC status to request errors, mark command-ready and card-int flags, clear interrupt state, and complete commands when all required flags are present. Completion removes the timer, maps socket status into `req->int_reg`, clears FIFO/DMA state, unmaps DMA, turns off the LED, and chains the next request.

## Dependencies
- TIFM core APIs and socket registers from `<linux/tifm.h>`.
- Memstick core host APIs and protocol request structures.
- DMA mapping through TIFM helpers, highmem mapping for long scatterlist buffers, tasklets, timers, and socket spinlocks.

## Integration Points
- Built by `CONFIG_MEMSTICK_TIFM_MS` as `tifm_ms.o`.
- Registers a `tifm_driver` matching `TIFM_TYPE_MS`.
- Assigns `sock->card_event` and `sock->data_event`, making the TIFM core call back into this driver on relevant interrupts.
- Exposes `msh->request` and `msh->set_param` to upper memstick card drivers.
- Power and interface settings program socket MS system and control registers.

## Risks
- Timeout handling calls `tifm_eject()` rather than only failing the active request, so persistent hardware stalls remove the socket.
- DMA is limited to power-of-two long-data lengths; other lengths use PIO and rely on FIFO packing correctness.
- Removal contains DMA unmap direction logic that should be carefully reviewed because it uses the inverse-looking direction expression relative to normal unmap paths.
- Completion and event handling run under `sock->lock`; chaining new requests from completion keeps interrupt-side behavior complex.
- Eject paths must drain pending memstick requests to avoid upper-layer hangs.

## Test and Build Signals
- Build target is `tifm_ms.o` under `CONFIG_MEMSTICK_TIFM_MS` with `TIFM_CORE`.
- Runtime signals include TIFM socket probe, memstick host registration, card/data event callbacks, LED activity, successful DMA and PIO transfers, and timeout ejection when hardware stops responding.
- Test with `no_dma=1`, serial and parallel modes, suspend/resume, card removal during active transfer, and both PRO and legacy block drivers above this host.
