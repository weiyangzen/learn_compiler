# Research: sources/linux/arch/powerpc/lib/copyuser_power7.S

## Purpose
This file provides a Power7-oriented optimized user-copy implementation, including a VMX-capable path and fault handling that can fall back to the generic base routine when necessary.

## Important APIs/Data Structures
Key entry points are `__copy_tofrom_user_power7` and `__copy_tofrom_user_power7_vmx`, with `__copy_tofrom_user_power7_vmx` exported. Important internal pieces are the `err1`/`err2`/`err3`/`err4` exception handlers and the saved original arguments on the stack.

## Control Flow
The non-VMX path aligns the source, performs a 128-byte bulk loop, then handles 64-byte, 32-byte, 16-byte, and short tails. Faults in the small path jump to `.Ldo_err1`, which reloads the original arguments and falls back into `__copy_tofrom_user_base`. Bulk faults unwind saved nonvolatile registers first, then also fall back. The VMX-capable path, further down the file, follows the same contract but uses vector operations when available and returns the number of bytes not copied on failure.

## Dependencies
It depends on the generic base routine from `copyuser_64.S`, PowerPC exception tables, and VMX enable/disable helpers when Altivec is configured.

## Integration Points
`copyuser_64.S` can branch here through feature-fixup sections. This makes the file an alternate implementation of the architecture uaccess primitive on specific CPUs.

## Risks
The code mixes optimized bulk copying with layered fallback semantics. Any mismatch between the Power7 fast path and the base routine's remaining-byte contract would be hard to detect and could surface only on faulting user addresses.

## Test/Build Signals
The makefile includes this object for `CONFIG_PPC_BOOK3S_64`, and the file exports the VMX entry point. It has no independent selftest; its primary signal is compatibility with the generic base routine and successful assembly/linking into the 64-bit user-copy stack.
