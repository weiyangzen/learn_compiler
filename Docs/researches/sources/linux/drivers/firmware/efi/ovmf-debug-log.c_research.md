# Research: sources/linux/drivers/firmware/efi/ovmf-debug-log.c

## Purpose

This file maps an OVMF firmware debug log buffer advertised through EFI and exposes it as a binary sysfs file under the EFI kobject.

## Important APIs/Data Structures

- `struct ovmf_debug_log_header` describes magic values, header/log sizes, ring offsets, truncation state, and firmware version.
- `ovmf_log_read()` copies bytes from the circular log window while respecting head/tail wrapping and mapped buffer bounds.
- `ovmf_log_bin_attr` exposes `ovmf_debug_log` read-only.
- `ovmf_log_probe()` validates magic, remaps the full buffer, records log pointers, and creates the sysfs binary file.

## Control Flow

Probe maps only the header, checks both OVMF magic values, logs firmware version and buffer size, unmaps the header, remaps the full header+log area, sets the log buffer pointer/size, updates binary attribute size, and registers it. Reads translate a sysfs offset relative to `head_off`, handle wraparound, clamp to `tail_off` or log size, and copy the valid range.

## Dependencies

It depends on EFI kobject setup, memremap/memunmap, sysfs binary attributes, and the OVMF debug-log table physical address supplied by EFI discovery code.

## Integration Points

The probe function is called by EFI core when it finds the OVMF debug log table. User space consumes the log through `/sys/firmware/efi/ovmf_debug_log` for firmware diagnostics.

## Risks

The ring-buffer metadata is firmware-owned and not locked here, so concurrent firmware updates could race reads. The sysfs attribute size is set to total mapped size rather than only log size, while reads clamp to log data. Bad header sizes after initial validation could still produce unsuitable mappings.

## Test/Build Signals

Build signals include EFI core with OVMF debug log support. Runtime signals include probe messages with firmware version/buffer size and a readable sysfs binary log on OVMF builds that advertise the table.
