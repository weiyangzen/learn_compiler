# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIRCG/CGOps.td

## Purpose

`CGOps.td` defines transient FIR CodeGen dialect operations used to represent expanded descriptor and array-addressing forms before final LLVM lowering.

## Important APIs and Data Structures

It defines dialect `fircg` and operations `fircg.ext_embox`, `fircg.ext_rebox`, `fircg.ext_array_coor`, and `fircg.ext_declare`. These operations use variadic operand segments for shape, shift, slice, subcomponent, substring, type parameters, source boxes, dummy-scope data, and storage metadata.

## Control Flow

Pre-CodeGen rewrites transform complex FIR operations such as embox, rebox, array coordinate, and declare into FIRCG extended forms. Extra class declarations compute ranks and operand segment start indices so later conversion can interpret variadic groups correctly.

## Dependencies

It includes MLIR symbol interfaces, FIR types, FIR attributes, and builtin attributes.

## Integration Points

`CodeGenRewrite` emits these operations and FIR-to-LLVM conversion consumes them. The dialect is also declared in `FIRDialect.h` as a small transient codegen dialect.

## Risks

Operand order and segment-size arithmetic are critical. Comments describe constraints such as no simultaneous shape and slice/subcomponent in `ext_rebox`; verifier coverage should enforce these. Incorrect rank calculations can corrupt descriptor lowering.

## Test/Build Signals

Build signals include successful generation of FIRCG operation classes. Test signals include rewrite tests from FIR to FIRCG, parse/print tests for extended syntax, rank helper behavior, and final FIRCG-to-LLVM lowering tests.
