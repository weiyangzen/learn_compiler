# Research: sources/llvm-project/clang/lib/Headers/msa.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/msa.h`
MIPS MSA intrinsic header enabled only under `__mips_msa`. It defines a parallel set of vector typedefs like the LSX header, but unlike LSX it overwhelmingly exposes APIs as direct `#define` aliases to `__builtin_msa_*` rather than inline wrappers. The visible surface is very broad: shifts, bit manipulation, compares, loads/stores, saturating arithmetic, dot products, shuffles, reductions, floating-point ops/conversions/classification, and scalar/vector cast helpers. Integration role is a thin public builtin namespace translation layer; risks are target-feature dependence and the sheer API breadth, but the header itself is mechanically simple once naming conventions are understood. Study note: compare with `lsxintrin.h` to see two different header styles for similar SIMD-ISA exposure.
