# Research: sources/linux/arch/arm64/kernel/pi/idreg-override.c

## Purpose
Parses very-early command-line feature override options and writes sanitized arm64 ID-register/software-feature override masks for the PI startup code.

## Important APIs/Data Structures
Important pieces are the `struct ftr_set_desc` tables describing overrideable fields, the alias table, `init_feature_override()`, and helpers such as `parse_hexdigit()`, `match_options()`, `__parse_cmdline()`, and `skip_spaces()`. The file writes into override objects like `id_aa64mmfr1_override`, `id_aa64pfr0_override`, and `arm64_sw_feature_override`.

## Control Flow
Boot-time initialization clears every override mask/value pair, records the incoming boot status, parses either built-in or FDT-provided bootargs, expands aliases such as `nokaslr` or `arm64.nomte`, and matches tokens against `<register>.<field>=<hex>` descriptors. Field-specific filters can reject values or trigger additional overrides, such as turning off all ZFR/SMFR fields when SVE/SME is disabled. Finally the resulting override structures are flushed to PoC because PI code may still be running with unusual cache/MMU state.

## Dependencies
Depends on libfdt, arm64 feature-field definitions, the prel64 PI relocation scheme, and command-line configuration such as `CONFIG_CMDLINE_FORCE` and `CONFIG_ARM64_LPA2`.

## Integration Points
Called by `early_map_kernel()` before the real kernel mapping is built so early boot and later feature detection can honor forced overrides from the command line, including virtualization mode, KASLR disablement, BTI/GCS/MTE toggles, and page-table behavior knobs.

## Risks
The parser intentionally supports only tightly constrained single-hex-digit field values, so extending field widths or aliases requires care. Because this runs extremely early and updates feature registers that influence mapping and EL mode decisions, bad overrides can prevent boot or force inconsistent feature state.

## Test/Build Signals
There is no logging here; the main signals are the alias table contents and the explicit cache flush of each override structure after parsing.
