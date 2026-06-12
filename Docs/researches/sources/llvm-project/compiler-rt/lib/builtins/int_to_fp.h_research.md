# Research: sources/llvm-project/compiler-rt/lib/builtins/int_to_fp.h

## Purpose
Parameterization header for generic integer-to-floating-point conversion builtins.

## Important APIs/Data Structures
Selects `src_t`, `usrc_t`, and `clzSrcT` from `SRC_I64`, `SRC_U64`, `SRC_I128`, or `SRC_U128`; selects `dst_t`, `dst_rep_t`, `DST_REP_C`, and `dstSigBits` from `DST_SINGLE`, `DST_DOUBLE`, or `DST_QUAD`. Defines `dstFromRep` for bitcasting a destination representation into a floating value.

## Control Flow
All control flow is preprocessor selection plus the inline `dstFromRep` union bitcast. Unsupported source or destination macro combinations emit compile-time errors.

## Dependencies
Includes `int_lib.h`; 128-bit source and quad destination require `__clzti2`, `__int128_t`/`__uint128_t`, and `tf_float` support from `int_types.h`.

## Integration Points
Included by `int_to_fp_impl.inc` after concrete conversion wrappers define source and destination macros.

## Risks
Incorrect macro combinations or target type availability break compilation or produce incorrect ABI representations. Quad support depends on target floating ABI detection.

## Test/Build Signals
Build signal is compile success for all concrete integer-to-float wrappers. Tests should cover each source signedness/width and destination precision combination configured by the target.
