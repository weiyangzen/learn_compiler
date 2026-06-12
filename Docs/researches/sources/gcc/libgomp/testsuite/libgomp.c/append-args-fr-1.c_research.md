# Research: sources/gcc/libgomp/testsuite/libgomp.c/append-args-fr-1.c

## Purpose
Exercises `declare variant` with `append_args(interop(...))`, dispatching across default and explicit devices and validating the interop object properties chosen by libgomp.

## Important APIs/Data Structures
The main globals record expected device type, device number, interoperability foreign-runtime id, and whether `targetsync` should be present before each dispatch. Principal OpenMP constructs are interop use(obj); interop use(obj2); declare variant(f0_1_tg_)     match(construct={dispatch}) append_args(interop(target)); declare variant(f0_1_tgsy_)   match(construct={dispatch}) append_args(interop(targetsync)); declare variant(f0_1_tgtgsy_) match(construct={dispatch}) append_args(interop(targetsync,target)); declare variant(f0_1_tgsy_c_cd_hi_hs_)   match(construct={dispatch}) append_args(interop(targetsync, prefer_type("cuda","cuda_driver", "hip", "hsa"))); ... . Notable dependencies visible at the source level are append-args-fr.h.

## Control Flow
`main` iterates over the default device and each explicit device choice, `do_check` classifies the active device kind, primes expected interop metadata, and `check_f0` dispatches through multiple `declare variant` entries before helpers validate the received objects.

## Dependencies
Source-level includes: append-args-fr.h. Harness directives request: do run. The file also depends on a sibling header that contains most of the variant table or validation logic.

## Integration Points
The file acts as a focused regression point inside the libgomp testsuite, tying together directive parsing, generated code, and runtime semantics for the named OpenMP feature.

## Risks
The main risk is narrow coverage: this file exercises a very specific execution shape, so nearby regressions may escape if they do not affect the chosen values, schedule, or target configuration.

## Test/Build Signals
Harness/build directives: do run. Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
