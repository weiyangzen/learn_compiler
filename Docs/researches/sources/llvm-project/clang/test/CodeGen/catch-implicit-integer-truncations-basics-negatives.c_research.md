# Research: sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-truncations-basics-negatives.c

Source group: `group-005761-34504c5a3c93`
Grouped report: `Docs/researches/groups/group-005761-34504c5a3c93_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-truncations-basics-negatives.c`
Purpose: negative coverage for sanitizer suppression attributes. It proves which `no_sanitize` groups disable implicit truncation instrumentation and which do not, separately for unsigned and signed truncation cases.

Important symbols/configuration: one `RUN:` line enables both truncation sanitizers in recover mode. Four `CHECK-DAG` metadata expectations capture the line-bound descriptors for two unsigned and two signed truncation sites. Functions are organized as `ignorelist_0` through `ignorelist_5` for both unsigned-int→unsigned-char and signed-int→signed-char returns.

Dependencies/integration role: depends on Clang attribute handling plus the same UBSan implicit-conversion runtime hook. It specifically documents sanitizer-group membership: `no_sanitize("integer")`, `("implicit-conversion")`, `("implicit-integer-truncation")`, and the matching exact subtype suppress checks; `no_sanitize("undefined")` and the opposite subtype do not.

Risks: semantic intent is encoded by comments and presence/absence of FileCheck calls, so group-renaming or sanitizer taxonomy changes would silently invalidate assumptions. The file is small but still tied to exact line numbers via `#line`.

Study notes: this is useful for understanding Clang’s sanitizer hierarchy rather than just CodeGen. The key observation is that implicit truncation sanitizers are not in the generic `"undefined"` group, and signed/unsigned truncation subgroups are independently suppressible.
