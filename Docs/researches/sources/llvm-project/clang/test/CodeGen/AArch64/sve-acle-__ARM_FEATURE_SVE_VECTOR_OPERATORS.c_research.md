# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-acle-__ARM_FEATURE_SVE_VECTOR_OPERATORS.c

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-acle-__ARM_FEATURE_SVE_VECTOR_OPERATORS.c`
Purpose: tests C-mode behavior of fixed-length SVE vector types (`arm_sve_vector_bits`) and `__ARM_FEATURE_SVE_VECTOR_OPERATORS`, especially ABI and conversion behavior across different vector lengths.

Important symbols/configuration: multiple `RUN` lines pin `-mvscale-min/max` to 1,2,4,8,16, giving fixed `__ARM_FEATURE_SVE_BITS` values from 128 to 2048. It includes `arm_sve.h`, conditionally defines fixed-length vector typedefs, checks global initializers, and verifies conversions between GNU vector types and VLSTs via `llvm.vector.insert/extract` and SVE intrinsics like `llvm.aarch64.sve.asrd`.

Dependencies/integration role: depends on preprocessor feature macros, fixed-length SVE type support, and ABI differences between GNU vectors and VLSTs. It documents that VLSTs are ABI-distinct from normal GNU vectors even when mostly interchangeable in expressions.

Risks: ABI behavior changes with width, so some checks are width-specific (`CHECK128` vs generic wide cases). The file references ACLE specification behavior directly, making it sensitive to spec interpretation changes.

Study notes: the key examples are `f2`, where a GNU vector is temporarily reinterpreted through scalable SVE IR to use an SVE operator, and `g`, where passing a VLST to a GNU-vector parameter can stay direct at 128 bits but requires an indirect temporary for wider fixed lengths.
