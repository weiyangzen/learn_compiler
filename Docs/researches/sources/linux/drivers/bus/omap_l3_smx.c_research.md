# Research: sources/linux/drivers/bus/omap_l3_smx.c

## Purpose

This file implements the OMAP3 L3 SMX interconnect error handler. It decodes 64-bit L3 error logs, reports the initiator and address involved in the fault, clears agent status, and claims application/debug interrupts for the OMAP3 interconnect fabric.

## Important APIs/Data Structures

- `struct omap3_l3` from `omap_l3_smx.h` stores the runtime register base and IRQ numbers.
- Decode helpers such as `omap3_l3_decode_error_code()`, `omap3_l3_decode_addr()`, `omap3_l3_decode_cmd()`, `omap3_l3_decode_initid()`, and `omap3_l3_decode_req_info()` isolate bit extraction from the 64-bit error log format.
- `omap3_l3_code_string()` and `omap3_l3_initiator_string()` map decoded enums/IDs to printable strings.
- `omap3_l3_app_irq()` is the shared IRQ handler for both application and debug error lines.
- `omap3_l3_block_irq()` emits the actual error report and warning once a block’s log has been read.

## Control Flow

- Probe allocates `struct omap3_l3`, maps the register space, and requests debug then application IRQs.
- When an IRQ fires, `omap3_l3_app_irq()` determines whether it is handling application or debug status, reads the corresponding sideband status register, finds the first asserted error source, and computes the agent base from the static `omap3_l3_bases` tables in the header.
- It then reads the block’s `L3_ERROR_LOG` and `L3_ERROR_LOG_ADDR`. If a log is present, `omap3_l3_block_irq()` decodes the error code and initiator, prints an error line plus `WARN_ON(1)`, and returns `IRQ_HANDLED`.
- After reporting, the handler `BUG_ON()`s if an application interrupt carried a timeout-class status bit, clears the agent status register, and writes the original error log back to clear it.
- Remove frees both IRQs, unmaps the register space, and frees the driver-private structure.

## Dependencies

- MMIO, interrupt, and platform driver support from the kernel core.
- Static register offsets, status-bit arrays, and enum definitions from `omap_l3_smx.h`.
- Optional OF matching via `omap3_l3_match[]`.

## Integration Points

- The driver consumes hardware L3 error status from the OMAP3 sideband interconnect registers and turns it into kernel diagnostics.
- Static agent-offset tables in the header tell the runtime code which block logged a given source bit.
- Platform code supplies the memory resource and two IRQ lines this driver requires.

## Risks

- The IRQ path handles only the first set status bit from the active status register; concurrent faults rely on refiring or persistence.
- `BUG_ON()` on timeout-class application errors makes some failures fatal by design, reflecting the driver’s assumption that these indicate unrecoverable fabric faults.
- The code uses raw 64-bit MMIO helpers and manual address tables, so any platform mismatch can easily yield confusing diagnostics.

## Test/Build Signals

- Build signal: registration happens at `postcore_initcall_sync(omap3_l3_init)`.
- Runtime signal: probe succeeds only if the memory resource and both IRQs are present and requestable.
- Fault signal: L3 errors appear as `pr_err()` lines naming the error class, initiator, and fault address, followed by a warning trace.
- Failure signal: application timeout faults trigger the explicit `BUG_ON()` path instead of a recoverable logged warning.
