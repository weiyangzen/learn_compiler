# Research: sources/linux/include/linux/soc/andes/irq.h

## Purpose
Defines Andes RISC-V interrupt and CSR constants for PMU overflow and supervisor local interrupt support.

## Important APIs/Data Structures
Macros define `ANDES_RV_IRQ_PMOVI`, `ANDES_RV_IRQ_LAST`, `ANDES_SLI_CAUSE_BASE`, and Andes CSR addresses `ANDES_CSR_SLIE`, `ANDES_CSR_SLIP`, and `ANDES_CSR_SCOUNTEROF`.

## Control Flow
There is no executable flow. Low-level irqchip and PMU/perf code use these constants when mapping Andes-specific interrupt causes and accessing CSR state.

## Dependencies
Consumers need RISC-V CSR accessors and interrupt-controller context. The header itself has no direct includes.

## Integration Points
The constants connect Andes PMU overflow handling to generic Linux interrupt and perf infrastructure.

## Risks
Incorrect cause numbers or CSR addresses can route PMU interrupts incorrectly or read/write the wrong CSR. Architecture guards must be handled by consumers.

## Test/Build Signals
Build signals are Andes irqchip or PMU users compiling. Runtime signals include PMU overflow interrupts on IRQ 18 and local interrupt enable/pending CSR behavior matching hardware.
