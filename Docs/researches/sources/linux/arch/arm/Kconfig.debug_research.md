# Research: sources/linux/arch/arm/Kconfig.debug

## Purpose
This file defines ARM-specific kernel debugging, unwinding, low-level UART, decompressor-debug, and early printk configuration. It is the policy layer that determines how early diagnostic output is produced on ARM and how stack traces are unwound.

## Important APIs/data structures
- `ARM_PTDUMP_DEBUGFS` and `ARM_DEBUG_WX` control page-table exposure and W+X boot-time validation.
- The unwinder choice is expressed through `UNWINDER_FRAME_POINTER`, `UNWINDER_ARM`, and `ARM_UNWIND`.
- `DEBUG_LL` is the main low-level debugging switch, followed by a large choice of platform/UART-specific selectors.
- `DEBUG_LL_INCLUDE` computes the assembly include file used by low-level output code.
- `DEBUG_UART_PHYS`, `DEBUG_UART_VIRT`, `DEBUG_UART_8250_SHIFT`, and related symbols parameterize generic UART debug back ends.
- `DEBUG_UNCOMPRESS`, `UNCOMPRESS_INCLUDE`, and `EARLY_PRINTK` link architecture debug policy to decompressor and early-console code.

## Control flow
- Developers first choose an unwinder implementation, then may enable low-level debugging via `DEBUG_LL`.
- If `DEBUG_LL` is enabled, a large choice block selects either platform-specific UART wiring or generic 8250/PL01x back ends.
- Parameter symbols derive physical/virtual base addresses, include files, access widths, and flow-control policy from that choice.
- `DEBUG_UNCOMPRESS` only becomes legal for non-multiplatform builds and feeds the decompressor build flags so `head.o` and debug output code can emit messages before the full kernel console exists.

## Dependencies
- Depends on many platform symbols from the ARM platform Kconfig tree.
- Drives assembly code in `arch/arm/boot/compressed/debug.S` and other debug include files through `CONFIG_DEBUG_LL_INCLUDE` and related config values.
- Interacts with generic debugfs, MMU, module, and tracing subsystems.

## Integration points
- The selected `DEBUG_LL_INCLUDE` file is consumed directly by low-level assembly output routines.
- `DEBUG_UNCOMPRESS` changes `arch/arm/boot/compressed/Makefile` behavior by adding `debug.o` and defining `DEBUG` for `head.o`.
- `EARLY_PRINTK` makes the low-level debug transport available as an early console after decompression.

## Risks
- The help text explicitly warns that `DEBUG_LL` makes the kernel non-portable across platforms with different UART definitions.
- Wrong UART physical/virtual addresses or wrong port selections can crash the system before normal console initialization.
- The decompressor debug path is deliberately restricted because many platform debug transports are unsafe in early boot contexts.

## Test/build signals
- Menu availability is strongly gated by platform symbols and MMU state.
- Build signals include `debug.o` being added to the decompressor and architecture-specific debug include selection.
- Runtime validation is visible through early serial output, successful stack traces, and optional page-table/W+X diagnostic messages in early boot logs.
