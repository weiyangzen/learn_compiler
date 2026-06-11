# Research: sources/llvm-project/clang/lib/Headers/htmintrin.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/htmintrin.h`
Purpose: architecture-specific hardware transactional memory support header for PowerPC and s390.

Important symbols/configuration:
- Requires `__HTM__`.
- On PowerPC:
  - typedefs for transaction status/failure registers: `texasr_t`, `texasru_t`, `texasrl_t`, `tfiar_t`, `tfhar_t`
  - state constants and many bit-extraction macros for TEXASR/TEXASRU fields
- On s390:
  - `tbegin` condition-code constants
  - `_HTM_FIRST_USER_ABORT_CODE`
  - packed/aligned transaction diagnostic block `struct __htm_tdb`
  - retry helpers:
    - `__builtin_tbegin_retry`
    - `__builtin_tbegin_retry_nofloat`

Dependencies/integration role:
- Provides the low-level register/status vocabulary consumed by higher-level XL-compat wrappers in `htmxlintrin.h`.
- Wraps compiler builtins such as `__builtin_tbegin`, `__builtin_tx_assist`, `__builtin_tbegin_nofloat`.

Risks:
- PowerPC bitfield extraction macros use `1 << SIZE`; large `SIZE` values would overflow `int`, though current call sites appear small.
- Macro-heavy register decoding is easy to misuse because input bit numbering is encoded indirectly.
- s390 diagnostic block layout is explicitly binary/packed and therefore ABI-sensitive.
- PowerPC macro names `_TEXASR_IMPLEMENTAION_SPECIFIC` / `_TEXASRU_IMPLEMENTAION_SPECIFIC` contain a spelling typo in the identifier.

Study notes:
- This file is mostly raw status decoding and retry scaffolding, not polished end-user ergonomics.
- The two architecture branches are conceptually separate APIs sharing only the “HTM” umbrella name.
