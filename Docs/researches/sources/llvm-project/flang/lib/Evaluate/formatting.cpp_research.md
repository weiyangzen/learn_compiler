# Research: sources/llvm-project/flang/lib/Evaluate/formatting.cpp

## Purpose
`formatting.cpp` implements the Fortran-source rendering layer for Flang evaluate IR objects. Its `AsFortran()` methods serialize constants, expressions, calls, designators, derived type constructors, descriptor inquiries, and assignments into syntax-like text used by dumps, diagnostics, module output, and debug-style round trips.

## Important APIs and Data Structures
- `ConstantBase<RESULT, VALUE>::AsFortran()` and the character-specialized `Constant<Type<TypeCategory::Character, KIND>>::AsFortran()` emit scalar and array constants, including `RESHAPE(...)` for rank greater than one.
- `ExpressionBase<RESULT>::AsFortran()` dispatches expression variants through `common::visit`.
- `Operation<D, R, O...>::AsFortran()` is the generic unary/binary operation printer.
- `ActualArgument::AsFortran()`, `ProcedureRef::AsFortran()`, `StructureConstructor::AsFortran()`, `DynamicType::AsFortran()`, and designator/reference printers are the main public formatting surfaces implemented here.
- `Precedence`, `ToPrecedence()`, and `SpellOperator()` encode precedence and spelling decisions for expression output.
- `EmitVar()` overloads centralize printing symbols, literals, optionals, variants, references, pointers, and indirections.

## Control Flow
Constant printing optionally opens `reshape(`, emits array constructor syntax for ranked constants, serializes each element according to type category, and appends shape metadata via `ShapeAsFortran()`. Expression printing is mostly variant dispatch: the outer `ExpressionBase` visit routes special sentinels such as BOZ literals, `NULL()`, substrings, and implied-do indices before delegating to each node's `AsFortran()`.

Operation printing first maps the derived operation and operands to precedence values, emits the operator prefix/infix/suffix, and inserts parentheses only where lower precedence or power associativity would otherwise change meaning. Procedure references handle passed-object arguments first, then the procedure designator, optional CUDA-style chevrons, and normal non-passed arguments.

## Dependencies
- Evaluate headers for calls, constants, expressions, folding, and tools.
- Semantics symbols, scopes, and module-output renaming context for symbol spelling.
- Parser character helpers for quoted literal spelling and uppercasing.
- LLVM `raw_ostream` and `raw_string_ostream` for stream-based rendering.

## Integration Points
- Declared `AsFortran()` APIs in `flang/Evaluate/formatting.h`, `constant.h`, `expression.h`, `variable.h`, `call.h`, and `type.h` are backed by this file.
- Module file emission depends on symbol renaming behavior in `EmitVar(Symbol)`.
- Folding and diagnostics can call `AsFortran()` to present expressions and types.
- Template instantiation macros at the end materialize formatting support for the evaluate template families.

## Risks
- Parenthesization bugs can produce misleading or non-equivalent Fortran text, especially around exponentiation, unary negation, logical `.NOT.`, concatenation, and negative literal constants.
- `printLbounds` is intentionally false; enabling it would emit non-standard `%lbound=` syntax that should not leak into module files.
- Constant byte/value formatting assumes the scalar classes' `AsFortran()` and integer decimal methods preserve target semantics.
- Symbol output is context-sensitive; missed module-file renamings can create unstable or invalid serialized names.

## Test and Build Signals
- The file is built into the `FortranEvaluate` library through `lib/Evaluate/CMakeLists.txt`.
- Useful signals include Flang tests that compare diagnostics, module files, expression dumps, or constant-folded source spellings.
- Regression tests should cover precedence-sensitive expressions, structure constructors, character constants with explicit kinds/lengths, procedure references with passed-object arguments, and ranked constants.
