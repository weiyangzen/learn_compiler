# Research: sources/linux/tools/unittests/test_cmatch.py

## Purpose
`test_cmatch.py` tests `kdoc.c_lex.CMatch`, especially matching and rewriting C-like macro calls with nested parentheses and kernel-doc transform patterns.

## Important APIs/Data Structures
The tests import `CMatch`, `KernRe`, and `run_unittest`. `TestCaseDiff` provides whitespace-relaxed comparison. Test classes cover search behavior, simple substitution, count-limited substitution, placeholder expansion, greedy placeholder errors, and realistic kernel transforms.

## Control Flow
Each test constructs a line or source block, applies `CMatch.search()` or `CMatch.sub()`, and compares output. `TestSubWithLocalXforms` defines transform tables for struct/function/variable contexts and applies them sequentially to kernel-like examples.

## Dependencies
It depends on local `tools/lib/python/kdoc` modules and Python `unittest`/`re`. The realistic transforms mirror kernel-doc xform behavior but are locally embedded in this test file.

## Integration Points
The CMatch class is a low-level parser support utility used by kernel-doc transformations. These tests protect transform behavior for macros such as `struct_group`, `DECLARE_BITMAP`, `__guarded_by`, `__acquires`, and related annotations.

## Risks
The file defines `TestCaseDiff` twice, which is harmless but can confuse edits. Some transform examples document known limitations, such as variadic `struct_group_tagged` handling. Dynamic or repeated test names could mask failures if future additions collide.

## Test/Build Signals
Run directly as a Python script or through `tools/unittests/run.py`. Passing tests indicate CMatch can handle nested macros and common kernel annotation rewrites.
