# Research: sources/linux/arch/powerpc/crypto/ppc-xlate.pl

## Purpose
Assembler distiller that normalizes PowerPC perlasm output across Linux, AIX, and macOS syntaxes. In this subset it is the translation stage that turns generated pseudo-assembly into assembler-acceptable PowerPC source.

## Important APIs/Data Structures
Core translator closures include `$globl`, `$text`, `$machine`, `$size`, `$asciz`, and `$quad` for directive rewriting plus mnemonic shims such as `$extrdi`, `$vmr`, `vsxmem_op`, `vcrypto_op`, `$lvx_u`, `$stvx_u`, and crypto/vector helpers. `%GLOBALS` tracks symbol names across platform-specific rewrites.

## Control Flow
The script consumes stdin line by line, strips comments/whitespace, normalizes local labels, peels off the leading mnemonic/directive, dispatches to a Perl closure when one exists, and prints rewritten text to the requested output file. Flavor checks drive symbol naming, endianness, ABI directives, and special handling like avoiding `vrsave` on `linux-ppc64le`.

## Dependencies
Depends on Perl and on callers emitting the pseudo-op vocabulary it understands. Linux mode emits `<asm/ppc_asm.h>` include lines and `_GLOBAL()` symbol form expected by the kernel build.

## Integration Points
Used by perlasm generators such as `ghashp10-ppc.pl`; it is effectively part of the crypto assembly build pipeline. Its output must match GNU as expectations and kernel symbol/section conventions.

## Risks
Translation bugs can silently generate wrong opcodes or wrong symbol metadata. Platform-specific branches, register text rewriting, and hand-encoded `.long` opcodes make regressions easy if new pseudo-ops are introduced without translator support.

## Test/Build Signals
Healthy build signals are successful generation for the target flavour and assembler acceptance of the rewritten file. Regression checks usually come from building generated crypto objects and comparing emitted instructions or running crypto self-tests.
