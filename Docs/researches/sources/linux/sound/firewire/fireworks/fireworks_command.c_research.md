# Research: sources/linux/sound/firewire/fireworks/fireworks_command.c

## Purpose

Builds and runs Fireworks EFW command transactions for hardware info, response address, transport mode, physical meters, clock source, and sample rate.

## Important APIs and Data Structures

The central helper is `efw_transaction()`, which constructs `struct snd_efw_transaction` headers. Public wrappers include `snd_efw_command_get_hwinfo()`, `snd_efw_command_get_phys_meters()`, `snd_efw_command_get_clock_source()`, `snd_efw_command_get_sampling_rate()`, `snd_efw_command_set_sampling_rate()`, `snd_efw_command_set_tx_mode()`, and `snd_efw_command_set_resp_addr()`.

## Control Flow

Each command allocates a command/response buffer, assigns a kernel sequence number under spinlock, sends through `snd_efw_transaction_run()`, validates category/command/version/status, copies response params, and converts big-endian fields for callers.

## Dependencies

Depends on `fireworks.h`, Fireworks transaction transport in `fireworks_transaction.c`, and firmware-defined EFC categories/status codes.

## Integration Points

Used by probe to discover hardware, by stream setup to set IEC61883 mode and sample rate, by PCM open for clock constraints, and by proc for diagnostics/meters.

## Risks

Wrong endian conversion would corrupt hardware capabilities. Sequence numbers must avoid the userspace range. Clock changes require a delay before reliable readback on some firmware.

## Test and Build Signals

Signals include successful hardware-info retrieval, clock get/set, physical meter reads, transport mode setting, and useful error messages for non-OK firmware statuses.
