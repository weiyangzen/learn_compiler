# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-fastmath.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-fastmath.c`
Purpose: Ensures certain PowerPC fast-math helper builtins lower to ordinary LLVM FP ops marked `fast`.

Important symbols/configuration: `__builtin_ppc_recipdivf/d` become `fdiv fast`; `__builtin_ppc_rsqrtf/d` become `sqrt` calls with `fast` followed by reciprocal division. The test uses external vector globals for operands and checks that subsequent `fadd` is not marked `fast` unless implied by the builtin result usage.

Dependencies: Depends on vector types understood by the PowerPC target and builtin lowering that maps to generic LLVM math rather than PPC-specific intrinsics. Runs on pwr7/pwr8 plus AIX and 32-bit AIX triples.

Integration role: This file checks semantic lowering choices for builtins that encode an optimization contract rather than a unique hardware instruction. It protects the “fast math flags are present” aspect of IR generation.

Risks: It does not verify backend instruction selection or whether more aggressive reassociation occurs later. The absence/presence of `fast` on neighboring ops is encoded in the textual checks and may need updates if Clang’s FMF propagation changes.

Study notes: These builtins are about IR flags, not special PPC intrinsics. That makes the test useful for understanding where frontend semantics cross into generic LLVM optimization space.
