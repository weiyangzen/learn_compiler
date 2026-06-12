# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_nvram.h

## Purpose
`sym_nvram.h` defines the supported NVRAM data formats and the public NVRAM setup/probe interface for the Symbios 53C8XX driver. It documents how Symbios, Tekram, and PA-RISC firmware configuration data is represented before being applied to host and target control blocks.

## Important APIs/Data Structures
- `struct Symbios_nvram` models the 368-byte Symbios EEPROM image, including header, controller flags, boot host table, sixteen target entries, SCAM table, spare device area, and trailer.
- `struct Symbios_target` stores per-target flags for disconnect, boot scanning, LUN scanning, tagged command queueing, bus width, sync offset, sync period, and timeout.
- `struct Tekram_nvram` models the 64-byte Tekram EEPROM image with sixteen target entries, host ID, feature flags, boot delay index, tag-depth index, and spare words.
- `struct Tekram_target` stores per-target parity, sync, disconnect, start, tags, wide negotiation, and sync-index values.
- `struct sym_nvram` is the union wrapper with type tags `SYM_SYMBIOS_NVRAM`, `SYM_TEKRAM_NVRAM`, and `SYM_PARISC_PDC`.
- Public functions under `SYM_CONF_NVRAM_SUPPORT` are `sym_nvram_setup_host()`, `sym_nvram_setup_target()`, `sym_read_nvram()`, and `sym_nvram_type()`.

## Control Flow
This header provides declarations and fallback inline stubs. When NVRAM support is enabled, `sym_read_nvram()` fills the union and type tag, setup functions consume the selected union member, and `sym_nvram_type()` reports the source. When support is disabled, setup calls become no-ops, reading sets type zero, and the type string is "No NVRAM".

## Dependencies
- Includes local `sym53c8xx.h` for driver configuration, `struct sym_device`, `struct sym_hcb`, and `struct sym_tcb` context.
- PA-RISC builds use the real `struct pdc_initiator`; non-PA-RISC builds define a dummy placeholder so the union shape remains compilable.
- The implementation in `sym_nvram.c` depends on the sizes and byte offsets defined here for checksum and EEPROM reads.

## Integration Points
- Adapter attach code can call `sym_read_nvram()` unconditionally when compiled with NVRAM support and then apply host and target settings.
- Target policy in `sym_hipd.h` uses flags derived from the target entries defined here.
- User-visible reporting uses the type tag values and `sym_nvram_type()` declaration.

## Risks
- The structures represent raw firmware/EEPROM formats; implicit padding or type-size changes would break offsets and checksums.
- `SYMBIOS_CHS_MAPPING` and `SYMBIOS_NO_NVRAM` share the same bit value, so consumers must be cautious about semantic interpretation.
- The fallback stub for `sym_nvram_setup_target()` has a reduced-looking signature compared with the enabled declaration, which is a compile-configuration risk if callers are not matched by preprocessor context.
- Tekram tag-depth and sync indices are interpreted by lookup logic in the implementation; out-of-range values must be masked or bounded there.

## Test/Build Signals
- Build should verify both NVRAM-enabled and NVRAM-disabled configurations.
- Static size checks are useful for `SYMBIOS_NVRAM_SIZE` and `TEKRAM_NVRAM_SIZE` because the implementation reads exact EEPROM byte counts.
- Runtime signals include detected NVRAM type, selected host ID, scan-order flag, avoid-reset flag, and per-target tag/sync/width policy.
