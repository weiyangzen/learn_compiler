# Research: sources/llvm-project/clang/test/Driver/arclite-link.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arclite-link.c`
Purpose: broader ARC runtime link-policy test: when arclite is required or not, suppression under `-nostdlib`, unused-argument behavior under compile-only ARC, and arm64e/macOS exceptions where arclite should not appear. Integration role: central coverage for `-fobjc-link-runtime` link job augmentation. Risk is strong dependency on SDK/deployment-version policy.
