# Research: sources/linux/arch/powerpc/include/asm/cpufeature.h

## Purpose
Defines module-loader facing PowerPC feature numbers derived from userspace hardware capability bits.

## Important APIs/data structures
`MAX_CPU_FEATURES` fixes the searchable feature space at 64 bits. `PPC_MODULE_FEATURE_VEC_CRYPTO` and `PPC_MODULE_FEATURE_P10` map selected `PPC_FEATURE2_*` bits into module feature numbers. `cpu_have_feature()` tests `cur_cpu_spec->cpu_user_features` or `cpu_user_features2` by feature index.

## Control flow
Module matching code passes a numeric feature ID to `cpu_have_feature()`, which selects the low or high 32-bit feature word and returns a boolean bit test result.

## Dependencies
Depends on `asm/cputable.h` and on the UAPI-defined `PPC_FEATURE*` bit assignments it reuses.

## Integration points
Used by module CPU feature matching so loadable code can express dependencies on specific PowerPC ISA capabilities exposed to userspace.

## Risks
The file assumes the feature numbering stays synchronized with `cputable.h` and UAPI capability bit definitions. A renumbering mistake would misclassify module compatibility.

## Test/build signals
Build signals include successful module feature matching compilation. Runtime confidence comes from modules loading or refusing correctly based on vector crypto and Power10 capability bits.
