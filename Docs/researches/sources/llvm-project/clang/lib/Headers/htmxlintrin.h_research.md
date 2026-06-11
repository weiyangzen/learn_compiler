# Research: sources/llvm-project/clang/lib/Headers/htmxlintrin.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/htmxlintrin.h`
Purpose: XL-compiler-compatible HTM wrapper layer built on top of Clang/GCC-style builtins.

Important symbols/configuration:
- Requires `__HTM__`; includes `htmintrin.h`.
- PowerPC branch:
  - buffer access macros: `_TEXASR_PTR`, `_TEXASRU_PTR`, `_TEXASRL_PTR`, `_TFIAR_PTR`
  - `TM_buff_type[16]`
  - wrappers: `__TM_simple_begin`, `__TM_begin`, `__TM_end`, `__TM_abort`, `__TM_named_abort`, `__TM_resume`, `__TM_suspend`
  - failure-query helpers: `__TM_is_user_abort`, `__TM_is_illegal`, `__TM_is_conflict`, `__TM_failure_code`, etc.
- s390 branch:
  - similar XL-compat wrappers using `__builtin_tbegin_nofloat`, `__builtin_tend`, `__builtin_tabort`
  - extra `__TM_non_transactional_store`

Dependencies/integration role:
- Depends directly on the low-level constants/macros/types from `htmintrin.h`.
- Gives users a stable XL-flavored API while Clang lowers to native builtins.

Risks:
- PowerPC buffer helpers assume a fixed 16-byte memory layout and cast raw bytes to register-width pointers; that is ABI and alignment sensitive.
- `__TM_begin` manually populates failure buffers differently on 32-bit vs 64-bit PowerPC, so mixed-ABI maintenance is delicate.
- s390 diagnostics trust `struct __htm_tdb::format == 1`; malformed or stale buffers silently degrade results.
- Many wrappers use `__builtin_expect(..., 1)`, encoding optimistic execution bias that is performance-oriented but not semantically meaningful.

Study notes:
- This header is the ergonomic layer; `htmintrin.h` is the status/bits layer.
- On PowerPC, `__TM_nesting_depth` has dual behavior: live status when currently transactional, saved-buffer status otherwise.
