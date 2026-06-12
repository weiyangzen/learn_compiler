# Research: sources/linux/arch/openrisc/kernel/Makefile

## Purpose
Kbuild manifest for the OpenRISC kernel subtree. It decides which core architecture objects, optional SMP pieces, and tracing helpers get linked into the final kernel.

## Important APIs/Data Structures
- build outputs: `head.o`, `setup.o`, `or32_ksyms.o`, `process.o`, `dma.o`, `traps.o`, `time.o`, `irq.o`, `entry.o`, `ptrace.o`

## Control Flow
GNU make evaluates the variable assignments and conditionals, then selects objects such as head.o, setup.o, or32_ksyms.o, process.o, dma.o, traps.o based on the active architecture configuration.

## Dependencies
- Selected build outputs include `head.o`, `setup.o`, `or32_ksyms.o`, `process.o`, `dma.o`, `traps.o`, `time.o`, `irq.o`

## Integration Points
- Integrates the listed objects into the architecture build, with link presence and ordering determined by the surrounding `CONFIG_*` selections.
- Downstream kernel entry, MM, and library code only exists in the final image if this manifest selects it.

## Risks
Build manifests are integration-critical because wrong object selection or generated-header settings can still link while omitting essential architecture behavior.

## Test/Build Signals
The practical signal is whether Kbuild selects the intended objects and generated artifacts for a given configuration and the resulting link succeeds.
