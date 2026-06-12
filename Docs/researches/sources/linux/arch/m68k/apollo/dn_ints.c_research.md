# Research: sources/linux/arch/m68k/apollo/dn_ints.c

## Purpose
Implements Apollo-specific interrupt-controller setup and per-IRQ mask/EOI operations.

## Important APIs/Data Structures
Defines `apollo_irq_chip` with `apollo_irq_startup()`, `apollo_irq_shutdown()`, `apollo_irq_eoi()`, and initialization entry `dn_init_IRQ()`.

## Control Flow
Startup unmasks the IRQ in PIC A or PIC B depending on IRQ number, shutdown masks it again, and EOI writes `0x20` to both PICs. `dn_init_IRQ()` declares a 16-vector user interrupt range starting at `VEC_USER + 96` and registers the fasteoi irq_chip for `IRQ_APOLLO..IRQ_APOLLO+15`.

## Dependencies
Depends on Apollo PIC register mappings from `asm/apollohw.h`, generic m68k IRQ-controller helpers, and the IRQ numbering scheme used by Apollo platform code.

## Integration Points
Installed by `config_apollo()` as `mach_init_IRQ`. Timer and device IRQ handlers on Apollo depend on the mask and EOI logic here.

## Risks
EOI unconditionally pokes both PICs, which is simple but assumes harmless behavior across all interrupt sources. IRQ numbering must stay aligned with the PIC bit layout or masking will affect the wrong lines.

## Test/Build Signals
Built for Apollo only. Runtime signals are successful timer and device interrupt delivery without stuck or unacknowledged interrupts.
