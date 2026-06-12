# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangExpressionVariable.cpp

## Purpose

`ClangExpressionVariable.cpp` implements the Clang-specific `ExpressionVariable` constructors and type accessor used by LLDB expression parsing. It turns frozen `ValueObject` data, raw `Value` instances, or parser-created names and Clang types into `ClangExpressionVariable` objects that can later participate in persistent variables, parser lookups, and JIT materialization.

## Important APIs and Data Structures

- `ClangExpressionVariable::ID` provides LLVM-style RTTI identity.
- Constructors initialize `m_flags`, `m_parser_vars`, `m_jit_vars`, and `m_frozen_sp`.
- `ValueObjectConstResult::Create(...)` is the key factory for storing expression variable data independent of the live source variable.
- `GetTypeFromUser()` wraps the frozen value object's `CompilerType` in `TypeFromUser`.

## Control flow

Construction is direct: empty/value/name+type forms create a `ValueObjectConstResult`, while the `ValueObjectSP` form adopts an existing frozen value object. `GetTypeFromUser()` reads the compiler type from `m_frozen_sp` and returns a user-facing type wrapper.

## Dependencies

This implementation depends on LLDB core value/value-object classes, execution context scope metadata, byte order/address-size information, and Clang `ASTContext` declarations pulled in through the header.

## Integration points

Instances are created by persistent state and expression declaration mapping code, then consumed by materializers and IR rewriting through parser/JIT variable metadata kept in the header-defined maps.

## Risks

The implementation assumes `m_frozen_sp` is valid before `GetTypeFromUser()` is called. Constructor choice controls whether the variable owns copied data or only wraps an existing object, which affects later dematerialization and persistent result behavior.

## Test/Build Signals

Build coverage should catch constructor signature drift against `ExpressionVariable` and `ValueObjectConstResult`. Runtime signals include expression results preserving type information, persistent variables retaining frozen data, and JIT materialization seeing expected byte order/address-size settings.
