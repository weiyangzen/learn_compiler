# Research: sources/linux/tools/lib/python/kdoc/xforms_lists.py

## Purpose
Defines C declaration transformation tables used by kernel-doc parsing to simplify Linux-specific annotations, macros, and attributes before regex parsing.

## Important APIs/Data Structures
`CTransforms` exposes `struct_xforms`, `function_xforms`, `var_xforms`, combined `xforms`, and `apply(xforms_type, source)`. Rules use `CMatch` token-aware patterns where possible and `KernRe` for string regex substitutions.

## Control Flow
`apply()` accepts a string or existing `CTokenizer`, selects the transform list by type, then applies each `(search, substitution)` in order. If a rule is a `KernRe`, it coerces the tokenizer back to string first. Unknown transform types return the original source.

## Dependencies
Imports `re`, `KernRe`, `CMatch`, and `CTokenizer`.

## Integration Points
`kdoc_parser.KernelDoc` calls this for function, struct/union, and variable prototypes before parameter/member extraction.

## Risks
Transform order is semantically important; moving rules can change parsing. Macro rewrites approximate kernel idioms and may become stale as headers introduce new annotations. Coercing to string before `KernRe` can drop tokenizer structure for later rules.

## Test/Build Signals
Unit tests should feed declarations using attributes, bitmap/hash/kfifo macros, struct-group macros, function annotations, `_noprof`, comments, and variable macros, then compare transformed C-like output.
