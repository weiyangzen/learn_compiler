# Research: sources/linux/arch/sh/Kconfig.cpu

## Purpose
Contains the SH processor-feature submenu, covering endianness choice and CPU-local features such as
FPU, DSP, ADC, store queues, and speculative return behavior.

## Important APIs/Data Structures
Important items are the endianness `choice` between `CPU_LITTLE_ENDIAN` and `CPU_BIG_ENDIAN`,
feature toggles like `SH_FPU`, `SH_FPU_EMU`, `SH_DSP`, `SH_ADC`, `SH_STORE_QUEUES`,
`SPECULATIVE_EXECUTION`, and the capability marker symbols such as `CPU_HAS_SR_RB` and
`CPU_HAS_FPU`.

## Control Flow
Kconfig flow is straightforward: users or defconfigs first choose endianness, then feature prompts
become available when the CPU family exposes the necessary capability symbols. Several symbols are
hidden capability markers that other files depend on but users do not directly set.

## Dependencies
Depends on family-level symbols selected in `arch/sh/Kconfig`, especially the `CPU_HAS_*` markers.
It also relies on Kconfig prompt and dependency mechanics to prevent impossible combinations.

## Integration Points
Integration is with the SH build rules and board code that need to know endianness, FPU
availability, register-bank semantics, or queue facilities. Compiler flags in `arch/sh/Makefile` are
particularly sensitive to these symbols.

## Risks
Risks are mostly dependency errors: exposing a prompt on the wrong CPU family would compile
unsupported code, while hiding a needed hidden symbol would break downstream assumptions. The
speculative execution option is especially architecture-specific and easy to misconfigure.

## Test/Build Signals
Build signals are successful menu generation and consistent symbol propagation into compiler flags
and object selection. There are no runtime tests in the Kconfig file.
