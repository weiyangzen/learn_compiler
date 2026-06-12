# Research: sources/linux/drivers/platform/x86/dell/dcdbas.h

## Purpose
`dcdbas.h` defines the shared structures, constants, and exported helper prototypes for Dell SMI and host-control operations used by `dcdbas.c` and the Dell SMBIOS SMM backend.

## Important APIs/Data Structures
The header defines limits such as `MAX_SMI_DATA_BUF_SIZE`, host-control action/type constants, SMI command magic, and SMM EPS signature. `struct smi_cmd` is the packed raw SMI request layout with register values and command buffer. `struct apm_cmd` describes host-control APM payloads. `struct smm_eps_table` describes firmware-provided WSMT/EPS buffers. `struct smi_buffer` holds virtual address, size, and DMA address. Exported prototypes are `dcdbas_smi_request()`, `dcdbas_smi_alloc()`, and `dcdbas_smi_free()`.

## Control Flow
The header has no runtime flow. It defines the layout that callers fill before invoking `dcdbas_smi_request()` and the buffer abstraction allocated by `dcdbas_smi_alloc()`.

## Dependencies
It includes Linux device, sysfs, and type headers. The structures rely on fixed-width integer types and packed layout because they are passed to firmware.

## Integration Points
`dcdbas.c` implements the declared helpers and sysfs macros. `dell-smbios-smm.c` includes this header to allocate a page-sized SMI buffer and issue SMBIOS calling-interface SMIs.

## Risks
Packed firmware ABI structures are sensitive to field size and alignment changes. The `smi_cmd.command_buffer[1]` trailing field is a legacy flexible-array pattern, so callers must ensure backing storage is large enough.

## Test/Build Signals
Build signals are mostly type/layout checks from users. Runtime validation comes indirectly through successful SMI allocation/request flows in `dcdbas.c` and SMBIOS SMM calls.
