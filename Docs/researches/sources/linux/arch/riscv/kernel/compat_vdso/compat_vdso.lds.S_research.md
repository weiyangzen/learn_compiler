# Research: sources/linux/arch/riscv/kernel/compat_vdso/compat_vdso.lds.S

## Purpose
Reuses the generic VDSO linker script for the 32-bit compat VDSO build.

## Important APIs/Data Structures
- The file consists of a single include of `../vdso/vdso.lds.S`.

## Control Flow
There is no runtime behavior. During preprocessing/linking, the compat build feeds this script to the linker with `COMPAT_VDSO` defined by the Makefile.

## Dependencies
Depends on the generic VDSO linker script and the compat-specific CPP flags from the local Makefile.

## Integration Points
Controls section layout and exported symbol visibility for `compat_vdso.so.dbg` and therefore the stripped compat VDSO image.

## Risks
- Compat correctness relies on the generic linker script honoring the `COMPAT_VDSO` mode correctly.

## Test/Build Signals
- The local Makefile places this script first in the link command, which is the key build signal for layout control.
