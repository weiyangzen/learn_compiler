# Research: sources/linux/arch/mips/econet/Kconfig

## Purpose
- Defines configuration choices for EcoNet MIPS SoCs and optional built-in DTB selection.

## Important APIs and Data Structures
- The main SoC choice currently exposes `SOC_ECONET_EN751221`, which selects clocks, IRQ, PCI, and SMP-related capabilities.
- A second choice selects the DTB, including `DTB_ECONET_NONE` and `DTB_ECONET_SMARTFIBER_XP8421_B`.

## Control Flow
- The whole menu is gated by `if ECONET`.
- Selecting the EN751221 family enables shared kernel capabilities; selecting the SmartFiber DTB pulls in `BUILTIN_DTB`.

## Dependencies
- Depends on Kconfig symbols for clocks, IRQ controllers, PCI, SMP, and DTB embedding.

## Integration Points
- Supplies the configuration knobs that make `init.c` and board DTB boot paths meaningful.

## Risks
- The Kconfig text assumes DT-based boot; misconfiguration with no DTB and no appended DT can leave the platform unbootable.

## Test/Build Signals
- Configuration signal is correct symbol selection for EN751221 plus optional built-in SmartFiber DTB.
