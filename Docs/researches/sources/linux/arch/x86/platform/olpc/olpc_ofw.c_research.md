# Research: sources/linux/arch/x86/platform/olpc/olpc_ofw.c

## Purpose
This file detects OLPC Open Firmware, maps its callback page-table entry into the kernel page tables, and exposes a serialized client-interface call helper.

## Important APIs/Data Structures
- `olpc_ofw_cif` stores the OFW client-interface entry point.
- `setup_olpc_ofw_pgd()` permanently installs the OFW PDE into the kernel page tables.
- `__olpc_ofw()` marshals arguments/results and performs the actual OFW callback under a spinlock.
- `olpc_ofw_detect()`, `olpc_ofw_present()`, and `olpc_ofw_is_installed()` expose detection state.

## Control Flow
- Detection checks for the OLPC OFW boot magic, validates the callback address, and reserves the top physical address range covering OFW.
- Later setup remaps the OFW page-directory page and copies the relevant PDE into the kernel swapper page tables.
- Runtime calls package arguments into a fixed integer array, invoke OFW while interrupts are serialized by `ofw_lock`, and copy back returned values.

## Dependencies
- Depends on boot parameters carrying OLPC OFW metadata, early ioremap, x86 paging helpers, and top-of-memory reservation helpers.

## Integration Points
- Provides the low-level firmware callback mechanism used by `olpc_dt.c` and OLPC platform detection code.

## Risks
- Invalid callback addresses or PDE setup would make firmware calls unsafe, so detection aggressively disables OFW on suspicious input.
- The argument marshalling uses 32-bit integer slots and assumes the specific OFW client-interface ABI.

## Test/Build Signals
- Built with `CONFIG_OLPC`.
- Runtime logs show OFW detection, invalid CIF addresses, or remap failures.
