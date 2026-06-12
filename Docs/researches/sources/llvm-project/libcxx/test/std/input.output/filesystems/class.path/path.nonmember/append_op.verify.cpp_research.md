# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.nonmember/append_op.verify.cpp

## Purpose
Negative compile test ensuring `operator/` is not found for two objects merely convertible to `path`.

## Important APIs/Data Structures
Nonmember path `operator/`, implicit conversion to `path`, and expected-error diagnostics.

## Control Flow
Two `ConvToPath` objects are divided with `/`; the verify test expects an invalid-operands diagnostic.

## Dependencies
Depends on `<filesystem>` and lit verify-mode checking.

## Integration Points
Protects overload constraints for path nonmember append so accidental implicit conversions do not create ambiguous or surprising operators.

## Risks
Overly permissive overloads can hijack unrelated `/` expressions and change overload resolution.

## Test/Build Signals
Compile test passes only when the expected error is emitted.
