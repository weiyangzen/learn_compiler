# Research: sources/llvm-project/flang/lib/Semantics/check-call.cpp

## Purpose

Implements semantic checking for Fortran procedure references. It validates implicit and explicit interfaces, rearranges keyword arguments, checks actual/dummy data and procedure argument association, applies elemental conformance rules, performs selected expression conversions, and adds intrinsic-specific semantic checks.

## Important APIs/data structures

- `CheckArguments(...)` is the top-level implementation exported by `check-call.h`.
- `CheckExplicitInterface(...)` validates a characterized procedure with an explicit interface and returns a diagnostic buffer.
- `CheckInterfaceForGeneric(...)` wraps explicit-interface checking for generic-resolution filtering.
- `CheckExplicitDataArg(...)` is the central data-dummy checker. It handles type, kind, rank, shape, pointer/allocatable, coarray, definability, CUDA data attributes, `%VAL`/`%REF`, and temporary-copy diagnostics.
- `CheckProcedureArg(...)` validates procedure dummy arguments, procedure pointers, elemental procedure restrictions, statement functions, procedure bindings, and explicit-interface compatibility.
- `RearrangeArguments(...)` maps positional and keyword actuals to dummy argument order and detects duplicates, unknown keywords, positional-after-keyword use, and excess actual arguments.
- `CheckElementalConformance(...)` enforces elemental procedure shape conformance and array requirements for `INTENT(OUT)`/`INTENT(INOUT)` actuals.
- Intrinsic helpers include `CheckAssociated`, `CheckCoReduce`, `CheckDate_And_Time`, `CheckEvent_Query`, `CheckImage_Index`, `CheckMaxMin`, `CheckMove_Alloc`, `CheckPresent`, `CheckReduce`, `CheckTransfer`, and `CheckFree`.
- Target-specific exported helpers include `CheckPPCIntrinsic`, `CheckWindowsIntrinsic`, and `CheckArgumentIsConstantExprInRange`.

## Control flow

`CheckArguments` first decides whether the call must also satisfy implicit-interface restrictions. For implicit or treated-as-implicit calls, it runs `CheckImplicitInterfaceArg` on each actual into a temporary buffer and suppresses follow-on checking if fatal errors occur. If procedure characteristics have an explicit interface, it calls `CheckExplicitInterface`; for known external procedures being treated as implicit, fatal explicit-interface diagnostics are folded into a warning about what would happen with an explicit interface.

`CheckExplicitInterface` temporarily redirects diagnostics to a local buffer, calls `RearrangeArguments`, iterates actual/dummy pairs, reports missing non-optional dummies, checks elemental conformance, and finally dispatches intrinsic-specific post-checks. The data-dummy branch characterizes actual expressions and delegates to `CheckExplicitDataArg`; the procedure-dummy branch delegates to `CheckProcedureArg`.

`CheckExplicitDataArg` proceeds in phases: character length and storage-sequence checks, optional scalar integer/logical conversions, type/rank/shape compatibility, polymorphic/coindexed/derived-type restrictions, assumed-shape/rank/size checks, definability for mutating dummies, temporary-copy warnings for volatile/asynchronous arguments, allocatable and pointer rules, coarray dummy rules, null pointer restrictions, target warnings, CUDA address-space compatibility, host intrinsic/device actual checks, deferred-length character warnings, and `%VAL`/`%REF` restrictions.

## Dependencies

The implementation depends on semantic utilities from `definable.h`, `pointer-assignment.h`, `flang/Semantics/tools.h`, `scope.h`, and `symbol.h`; evaluate utilities from `characteristics.h`, `check-expression.h`, `fold-designator.h`, `shape.h`, and `tools.h`; parser diagnostics from `flang/Parser/message.h`; and LLVM `StringSet` for name sets. It relies heavily on `evaluate::FoldingContext`, `parser::ContextualMessages`, `characteristics::DummyArgument`, `TypeAndShape`, `DummyDataObject`, `DummyProcedure`, and `evaluate::ActualArgument`.

## Integration points

This file sits between call resolution and final semantic diagnostics. It mutates actual arguments when accepted conversions are allowed, so downstream lowering sees converted expressions. It calls pointer-assignment validation for pointer dummy association, definability checking for `INTENT(OUT/INOUT)` and procedure pointers, CUDA semantic helpers for address-space compatibility, and intrinsic characterization for special operations such as `REDUCE` and `CO_REDUCE`. Generic resolution uses the same explicit-interface checker with relaxed diagnostic handling.

## Risks

The implementation encodes many Fortran standard constraints and extension gates in one path, so changes can easily introduce diagnostic regressions. Important risk areas include storage-sequence association length/extent calculations, assumed-rank exceptions, nullable allocatable/pointer handling, elemental shape conformance, volatile/asynchronous temporary-copy diagnostics, CUDA host/device address-space compatibility, and intrinsic-specific argument indexing. Because actual arguments are mutable, a failed or speculative check must not leave conversions that affect later generic candidates incorrectly.

## Test/build signals

Build coverage requires successful compilation with the evaluate, parser, and semantics libraries. Test signals should include semantic diagnostics for implicit interfaces, keyword argument association, explicit-interface type/rank/kind mismatches, scalar-to-array sequence association, short character/array warnings versus errors, allocatable/pointer dummy restrictions, coarray dummies, procedure dummy compatibility, elemental procedure conformance, CUDA dummy/actual address-space checks, and all intrinsic-specific helpers named in `CheckSpecificIntrinsic`.
