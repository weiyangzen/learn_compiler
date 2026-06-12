# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/split-dwarf-expression-eval-bug.cpp

## Purpose

This split-DWARF regression test covers a historical expression-evaluation crash involving multiple CUs, namespaces, and a stopped frame inside a member function. It ensures LLDB can evaluate a global from one DWO-backed CU while stopped in another namespaced class context.

## Important APIs/Data Structures

The source has three preprocessor personalities: `ONE` defines `bool bool_in_first_cu`, `TWO` defines another global and namespace `NS::f`, and `THREE` defines `NS::S::foo()` plus `main`. Test APIs include `%clangxx_host -gsplit-dwarf -g`, LLDB `br set -n foo`, `run`, and `expression bool_in_first_cu`.

## Control Flow

The lit flow compiles this file three times with different macros, links the objects, breaks in `NS::S::foo`, runs, and evaluates `bool_in_first_cu`. FileCheck expects `(bool) $0 = true`, proving LLDB found and evaluated the global across split compile units without crashing.

## Dependencies

It depends on non-Darwin/non-Windows split-DWARF support, C++ namespace/class debug info, LLDB expression evaluation, and FileCheck. The test uses host C++ compilation and a real linked executable.

## Integration Points

This integrates with LLDB's split-DWARF CU loading, namespace lookup, expression parser context construction, and global variable resolution. It specifically protects cross-CU lookup when the current frame's namespace also appears in an unrelated CU.

## Risks

The risk is loading or selecting the wrong namespace context, failing to import a needed DWO, or crashing while merging namespace/type information across CUs. Because the setup is precise, simplifying it could miss the original bug.

## Test and Build Signals

Passing signals are successful three-object split-DWARF build, a breakpoint hit in `foo`, and LLDB expression output `(bool) $0 = true`. Platform exclusions are expected build metadata.
