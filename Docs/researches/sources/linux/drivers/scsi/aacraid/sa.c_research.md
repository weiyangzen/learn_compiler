# Research: sources/linux/drivers/scsi/aacraid/sa.c

## Purpose

`sa.c` implements the ARM/SA Drawbridge-specific miniport for older AAC adapters. It provides interrupt handling, interrupt mask control, firmware notification, synchronous mailbox commands, health checks, register mapping, and initialization for SA-class controllers.

## Important APIs and Data Structures

- Interrupt path: `aac_sa_intr`, `aac_sa_disable_interrupt`, and `aac_sa_enable_interrupt`.
- Firmware command path: `sa_sync_cmd`, `aac_sa_notify_adapter`, `aac_sa_interrupt_adapter`, and `aac_sa_start_adapter`.
- Adapter lifecycle: `aac_sa_check_health`, `aac_sa_restart_adapter`, `aac_sa_ioremap`, and `aac_sa_init`.
- It uses `struct aac_dev`, `dev->regs.sa`, SA doorbell and mailbox registers, `union aac_init`, `struct aac_queue`, and common FIB/queue structures processed by shared code.

## Control Flow

`aac_sa_init` installs SA-specific adapter operations, maps the adapter BAR, checks self-test and kernel panic bits in `Mailbox7`, waits for `KERNEL_UP_AND_RUNNING`, clears/enables interrupts, initializes shared adapter communication with `aac_init_adapter`, requests the shared IRQ, enables interrupts again, and starts firmware by sending the init structure base address through `aac_sa_start_adapter`.

The interrupt handler reads the primary doorbell register and masks it with the inverse SA interrupt mask. It handles firmware printf events, adapter normal command-ready events with `aac_command_normal`, and adapter normal response-ready events with `aac_response_normal`, clearing doorbells and raising completion signals as needed. Synchronous commands write mailboxes, clear doorbell state, ring the synchronous command doorbell, poll for completion up to 30 seconds, read mailbox return values, and clear the completion bit.

## Dependencies

The file depends on Linux PCI, interrupt, delay/time, completion, spinlock, and SCSI host APIs. It relies on `aacraid.h` for SA register accessors, doorbell constants, FIB and queue definitions, and adapter operation wrappers. It calls shared functions from `commsup.c` and `dpcsup.c`, especially `aac_printf`, `aac_command_normal`, `aac_response_normal`, `aac_init_adapter`, and `aac_rx_deliver_producer`.

## Integration Points

- `linit.c` maps Adaptec 5400S, Dell PERC2/QC, HP NetRAID-4M, and related identities to `aac_sa_init`.
- Command delivery reuses `aac_rx_deliver_producer`, so SA initialization integrates with the same legacy queue format as RX producer mode.
- Shared reset code can call `aac_sa_restart_adapter`, but this implementation returns `-EINVAL`, meaning SA does not provide the reset support used by newer variants.
- `commsup.c` receives SA AIFs through the normal command queue and handles firmware events in the shared command thread.

## Risks

- SA interrupt masking is inverted compared with other variants; using the wrong mask interpretation would service disabled interrupts or ignore enabled ones.
- `aac_sa_restart_adapter` is unsupported, limiting recovery options after health failures.
- The start command passes only a 32-bit init physical address, so DMA placement must satisfy legacy addressing constraints.
- Error unwinding in `aac_sa_init` has separate IRQ and ioremap labels; incorrect ordering can free an IRQ that was not registered or leave interrupts enabled.
- Since delivery reuses RX producer logic, SA-specific queue behavior must remain compatible with the shared producer queue implementation.

## Test and Build Signals

Build signals include valid SA register access macros and shared RX delivery symbol availability. Runtime signals include successful BAR mapping, mailbox health transition to `KERNEL_UP_AND_RUNNING`, working shared IRQ handling for printf/command/response doorbells, successful synchronous init command, queue completions via `aac_response_normal`, and clear failure behavior for unsupported adapter reset.
