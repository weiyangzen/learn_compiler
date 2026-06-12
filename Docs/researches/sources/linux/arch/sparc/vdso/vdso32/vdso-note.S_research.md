# Research: sources/linux/arch/sparc/vdso/vdso32/vdso-note.S

## Purpose
Emits the Linux PT_NOTE payload for the compat 32-bit SPARC vDSO image.

## Important APIs/Data Structures
- Uses the same `ELFNOTE_START` or `ELFNOTE_END` structure as the native vDSO note file to publish `LINUX_VERSION_CODE`.

## Control Flow
- Declarative assembly only: it writes one version note section for the compat image.

## Dependencies
- Consumed by the compat vDSO link step.

## Integration Points
- Adds metadata to the 32-bit vDSO image for tooling and inspection symmetry with the native image.

## Risks
- Low risk, but a malformed note would still produce mismatched metadata between native and compat vDSOs.

## Test/Build Signals
- Build signal is presence of the expected PT_NOTE contents in the compat vDSO.
