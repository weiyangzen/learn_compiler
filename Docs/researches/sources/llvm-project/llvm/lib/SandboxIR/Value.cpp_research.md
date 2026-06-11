# Research: sources/llvm-project/llvm/lib/SandboxIR/Value.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/SandboxIR/Value.cpp`
- Purpose: base implementation for SandboxIR values: identity, use/user iteration, type lookup, and whole-value use replacement.
- Important symbols: constructor `Value::Value`, `use_begin`, `user_begin`, `getNumUses`, `getType`, `replaceUsesWithIf`, `replaceAllUsesWith`, debug UID/dump helpers.
- Dependencies: depends on `Context` for type/value lookup and on `User`/`Use` wrappers for iteration and callbacks.
- Integration role: foundational wrapper behavior shared by constants, users, instructions, arguments, blocks, and globals.
- Risks: replacement APIs assert exact type equality via the wrapped type objects; callback/tracking logic only applies where a SandboxIR user wrapper exists, so unmapped LLVM users are skipped by the observer layer.
- Study notes: the debug UID (`SB<n>.`) is assigned from context state at construction time and is only for diagnostics, not stable semantic identity.
