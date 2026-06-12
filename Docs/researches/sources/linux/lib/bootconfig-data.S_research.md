# Research: sources/linux/lib/bootconfig-data.S

## Purpose
`bootconfig-data.S` embeds a default bootconfig payload into the kernel image.

## Important APIs and Data Structures
The assembly exports `embedded_bootconfig_data` and `embedded_bootconfig_data_end` in the `.init.rodata` section. The payload is included with `.incbin "lib/default.bconf"`.

## Control Flow
There is no executable control flow. The assembler places raw bootconfig bytes between the two global labels so C code can compute the size by subtraction.

## Dependencies
The file depends on the build system providing `lib/default.bconf` at assembly time and on consumers knowing the two symbol names.

## Integration Points
`bootconfig.c` uses these labels under `CONFIG_BOOT_CONFIG_EMBED` via `xbc_get_embedded_bootconfig()` to return a pointer and size for early boot parsing.

## Risks
The embedded file must exist and contain valid bootconfig text. Because the section is init-only rodata, consumers must parse or copy it during init lifetime.

## Test/Build Signals
Build failure will occur if `lib/default.bconf` is missing. Runtime validation is through bootconfig parser success when embedded bootconfig is enabled.
