# Research: sources/llvm-project/lldb/source/ValueObject/DILEval.cpp

## Purpose

`DILEval.cpp` implements the evaluator for LLDB's Data Inspection Language (DIL). It walks AST nodes produced by the DIL parser and returns `lldb::ValueObjectSP` results for variable lookup, unary and binary operators, member access, array subscripting, bitfield extraction, literals, and C-style casts. The evaluator is intended to back `frame variable` / `StackFrame::GetValueForVariablePath` style inspection without invoking the full expression parser.

## Important APIs/Data Structures

- `lldb_private::dil::Interpreter` is the main visitor. Its `Evaluate` method dispatches through `ASTNode::Accept`, and its `Visit` overloads implement behavior for `IdentifierNode`, `UnaryOpNode`, `BinaryOpNode`, `MemberOfNode`, `ArraySubscriptNode`, `BitFieldExtractionNode`, `IntegerLiteralNode`, `FloatLiteralNode`, `BooleanLiteralNode`, and `CastNode`.
- `LookupIdentifier` resolves registers with `$name`, locals from the current `StackFrame`, and instance variables through the current function/block instance name.
- `LookupGlobalIdentifier` searches the current compile unit's globals first, then target image globals.
- `UnaryConversion`, `ArithmeticConversion`, `PromoteSignedInteger`, and `ConversionRank` encode C-like integer promotions, array-to-pointer conversion, bitfield promotion, and usual arithmetic conversion logic.
- `EvaluateBinaryAddition`, `EvaluateBinarySubtraction`, `EvaluateBinaryMultiplication`, `EvaluateBinaryDivision`, and `EvaluateBinaryRemainder` validate operand types and create constant result `ValueObject`s.
- `PointerOffset` handles pointer plus/minus integer arithmetic using the pointee byte size.
- `PickIntegerType` chooses the compiler integer type for a literal, honoring suffix and radix rules.
- `VerifyArithmeticCast`, `VerifyCastType`, and `Visit(const CastNode &)` classify and perform arithmetic, enum, and pointer casts.

## Control Flow

Evaluation starts with `Interpreter::Evaluate`, which calls the AST visitor and normalizes a null value object into a `DILDiagnosticError`. Operators that should decay references call `EvaluateAndDereference`, while operations such as address-of and member access evaluate operands without automatic dereference where required.

Identifier evaluation resolves locals/registers first and then globals if the expression options permit global lookup. Unary dereference tries dynamic values and, optionally, synthetic values; address-of delegates to `ValueObject::AddressOf`; unary plus/minus apply unary conversion and scalar validation. Binary operations evaluate both operands, check that the two type systems use the same plugin, perform arithmetic conversion, then route to scalar math or pointer arithmetic cases.

Member access validates `.` versus `->` if requested, supports synthetic dereference fallback, then uses `ValueObject::GetChildMemberWithName` and optional synthetic/dynamic representations. Array subscript supports pointers, arrays, scalar bit extraction, Objective-C synthetic containers, incomplete arrays, and synthetic children. Cast evaluation first validates source/target compatibility, dereferences references after validation, and finally delegates to `ValueObject` factory/cast helpers.

## Dependencies

This file depends on DIL AST and diagnostic definitions from `DILAST.h` and `DILParser.h`; LLDB execution context objects such as `Target`, `StackFrame`, `CompileUnit`, and `RegisterContext`; type services through `TypeSystem` and `CompilerType`; and value creation/conversion through `ValueObject`, `ValueObjectRegister`, and `ValueObjectVariable`. It uses LLVM `Expected`, `Error`, `APInt`, `APFloat`, formatting helpers, and LLDB logging for cast-size failures.

## Integration Points

The evaluator is coupled to `DILParser.cpp` through AST node kinds and source locations used in diagnostics. It is coupled to `ValueObject.cpp` for almost all runtime value behavior: `Dereference`, `AddressOf`, `GetDynamicValue`, `GetSyntheticValue`, scalar conversion, child lookup, synthetic array members, bitfield children, and constant result factories. It also affects user-facing `frame variable` behavior when `target.experimental.use-DIL` is enabled and when API callers use DIL modes through `GetValueForVariablePath`.

## Risks

The evaluator mixes C/C++ semantic rules with debugger-specific `ValueObject` behavior, so edge cases around references, synthetic values, dynamic values, incomplete types, Objective-C pointers, and bitfields can differ from compiled-language semantics. Pointer arithmetic checks avoid void pointers and non-divisible pointer differences, but still relies on `GetValueAsUnsigned` and target byte sizes. Integer and floating conversions depend on the current compile unit type system, so frames without compile unit/module language information fail early. `CreateValueObjectFromNullptr` appears to pass `reinterpret_cast<const void *>(zero)` style data through the factory path, which should be treated carefully because null pointer data backing is easy to mishandle. Cast support is intentionally limited; unsupported aggregate/class casts surface diagnostics rather than falling back to full expression evaluation.

## Test/Build Signals

Within the listed files, build sensitivity is visible through direct includes of `DILAST.h`, `DILParser.h`, `ValueObject.h`, `ValueObjectRegister.h`, and `ValueObjectVariable.h`, plus many `CompilerType` and `ExecutionContext` calls that must stay ABI-compatible. The strongest behavioral signals are successful diagnostics from `DILDiagnosticError`, valid `ValueObjectSP` results from every `Visit` path, and correct interaction with `ValueObject` factories for literals, arithmetic results, casts, address creation, and pointer dereference.
