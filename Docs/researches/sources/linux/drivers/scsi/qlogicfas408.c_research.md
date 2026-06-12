# Research: sources/linux/drivers/scsi/qlogicfas408.c

## Purpose

This file implements the shared QLogic FAS408 SCSI controller logic used by wrappers such as the ISA `qlogicfas` driver and PCMCIA users. It contains register programming, pseudo-DMA data movement, command issue/completion, interrupt handling, error handling, chip setup, and exported callbacks for SCSI host templates.

## Important APIs/Data Structures

- `ql_zap()`: resets the SCSI bus/chip and restores the selected register bank.
- `ql_pdma()`: performs PIO pseudo-DMA transfers to or from scatter-gather buffers using byte and optional longword FIFO operations.
- `ql_wai()`: polls for controller interrupt/error completion with `WATCHDOG` timeout and abort/reset awareness.
- `ql_icmd()`: programs controller registers, writes the CDB, stores the current command in `priv->qlcmd`, and starts selection/command transfer.
- `ql_pcmd()`: processes the selected command through data, status, message, and disconnect phases, setting SCSI result bytes.
- `qlogicfas408_ihandl()`: public IRQ handler that takes the host lock and dispatches to the internal handler.
- `qlogicfas408_queuecommand()`: SCSI queuecommand wrapper generated from `qlogicfas408_queuecommand_lck()`.
- Exported helpers: `qlogicfas408_info()`, `qlogicfas408_abort()`, `qlogicfas408_host_reset()`, `qlogicfas408_biosparam()`, `qlogicfas408_get_chip_type()`, `qlogicfas408_setup()`, `qlogicfas408_detect()`, and `qlogicfas408_disable_ints()`.
- `struct qlogicfas408_priv`: private host state defined in the header and used here for ports, current command, abort state, initiator ID, and interrupt type.

## Control Flow

A wrapper driver first calls `qlogicfas408_detect()`, `qlogicfas408_get_chip_type()`, and `qlogicfas408_setup()` during probe. For each SCSI command, `qlogicfas408_queuecommand_lck()` rejects commands targeting the initiator ID, waits for any active command to finish, and calls `ql_icmd()`.

When the controller interrupts, `qlogicfas408_ihandl()` runs under the host lock. The internal handler verifies a real interrupt, handles spurious/no-command cases, calls `ql_pcmd()` for the current command, clears `priv->qlcmd`, and calls `scsi_done()`. `ql_pcmd()` validates interrupt sequence state, optionally transfers data through `ql_pdma()` over each scatterlist entry, waits for status/message phases, sets host/status/message bytes, and handles timeout, parity, reset, abort, and bad-interrupt cases.

Abort and reset handlers set `priv->qabort`, reset hardware via `ql_zap()`, and return SCSI EH success.

## Dependencies

The implementation depends on low-level port I/O (`inb`, `outb`, `insl`, `outsl`), SCSI command/result helpers, scatter-gather APIs, host locking, and exported SCSI midlayer functions. It depends heavily on register-bank macros, timing constants, transfer configuration macros, and private-state accessors from `qlogicfas408.h`.

## Integration Points

- Host-template callbacks in wrapper drivers call the exported queue, abort, reset, info, and BIOS geometry functions.
- IRQ registration in wrapper drivers points at `qlogicfas408_ihandl()`.
- `scsi_done()` returns completed commands to the SCSI core.
- `scsi_for_each_sg()`, `scsi_bufflen()`, `scsi_sg_count()`, and `sg_virt()` integrate block-layer buffers with the PIO transfer engine.
- Exported symbols let other modules reuse the common FAS408 logic.

## Risks

- Several loops are polling hardware state; comments identify historical concerns about non-terminating waits, and some loops still rely on watchdog or abort state.
- `qlogicfas408_detect()` uses repeated XOR reads from the same register; the logic is hardware-specific and may be opaque or fragile.
- Pseudo-DMA assumes CPU-visible scatterlist virtual addresses and transfer sizes below the controller limit noted in comments.
- The driver serializes by busy-waiting on `priv->qlcmd`, so missed interrupts can stall command submission.
- `qlogicfas408_host_reset()` comments mention a legacy NULL-`cmd` caller, but the implementation dereferences `cmd`, making that path unsafe if still reachable.
- Error reporting depends on correctly setting host/status/message bytes in many early-return paths.

## Test/Build Signals

- Build signals include successful export of all shared symbols and compilation of wrapper host templates.
- Probe signals come from callers successfully detecting, setting up, and requesting IRQs for FAS408 hardware.
- Runtime signals include interrupt-driven command completion, correct scatter-gather transfers, and sane status/sense behavior under CHECK CONDITION.
- Fault signals to test include no-connect, parity error, timeout, abort, host reset, and bad interrupt sequence handling.
