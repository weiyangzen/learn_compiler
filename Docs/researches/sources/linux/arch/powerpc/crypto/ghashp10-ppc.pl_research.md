# Research: sources/linux/arch/powerpc/crypto/ghashp10-ppc.pl

## Purpose
Perl perlasm generator for PowerISA 2.07 GHASH routines. It emits VMX/VSX carryless-multiply assembly for table initialization and GHASH multiply/update entry points, then pipes the generated text through `ppc-xlate.pl` to produce Linux-ready assembly.

## Important APIs/Data Structures
Key generated symbols are `.gcm_init_p10`, `.gcm_init_htable`, and `.gcm_gmult_p10`. The script models register allocation with Perl variables like `$Xl/$Xm/$Xh`, chooses 32-bit vs 64-bit ABI stack/save forms from `$flavour`, and relies on translator pseudo-ops such as `lvx_u`, `stvx_u`, and endian-conditional `le?` mnemonics.

## Control Flow
Control flow is generation-time rather than runtime: parse `$flavour`, locate `ppc-xlate.pl`, open a pipe to it, emit a large assembly template, and let the translator rewrite pseudo-instructions and platform details. The generated runtime flow precomputes GHASH tables, preserves `vrsave`, loads H/Xi vectors, performs `vpmsumd` multiply/reduce steps, and stores results back to the caller buffers.

## Dependencies
Depends on Perl, the sibling `ppc-xlate.pl` translator, and Linux PowerPC assembler conventions from `<asm/ppc_asm.h>`. The emitted assembly assumes vector crypto support and Linux symbol/section rules.

## Integration Points
Feeds the PowerPC crypto build where generated assembly is assembled and linked with the kernel GHASH implementation. It integrates with callers via stable exported entry-point names and with the translator via the custom pseudo-op vocabulary.

## Risks
High risk areas are ABI selection mistakes, endian rewrites, and silent drift between pseudo-instruction expectations and translator behavior. Because the real logic lives in an embedded assembly string, review and static checking are harder than in C.

## Test/Build Signals
Build signal is successful perlasm translation and assembly of the generated output for both 32-bit and 64-bit flavours. Useful validation signals are crypto self-tests for GHASH/GCM correctness and objdump inspection that the expected VMX polynomial-multiply instructions are present.
