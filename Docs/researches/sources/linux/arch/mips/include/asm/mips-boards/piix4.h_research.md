# Research: sources/linux/arch/mips/include/asm/mips-boards/piix4.h

## Purpose
This header defines configuration-space and PM I/O register fields for the Intel PIIX4 southbridge as used on MIPS boards such as Malta.

## Important APIs/data structures
- PCI config offsets and masks for PIRQ routing, SERIRQ, top-of-memory, deterministic latency, IDE timing, and power-management configuration.
- PM I/O space offsets and masks such as `PIIX4_FUNC3IO_PMSTS`, `PIIX4_FUNC3IO_PMCNTRL`, and suspend type bits.
- `PIIX4_SUSPEND_MAGIC`: data for a special PCI cycle used in suspend flows.

## Control flow
Typical board-support flow is:
1. Enumerate the PIIX4 function and read/write the listed config bytes/words.
2. Enable SERIRQ, IDE decode, or PM register blocks as needed.
3. Use PM I/O registers to detect power-button events or request suspend states.

## Dependencies
- No direct includes; intended to be consumed by PCI and PM code with config-space access helpers already available.

## Integration points
- Malta or similar board code configuring legacy southbridge behavior.
- Suspend/shutdown support and IRQ routing setup.

## Risks
- All semantics are encoded as raw offsets and bit masks, so misuse can alter southbridge behavior in hard-to-debug ways.
- The header assumes a PIIX4-compatible device; using it on a close-but-not-identical bridge is risky.

## Test/build signals
- Build signal is straightforward inclusion by southbridge-support code.
- Runtime signals include correct IDE decode, IRQ routing, and suspend/power-button handling.
