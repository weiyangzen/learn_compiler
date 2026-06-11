# Research: sources/llvm-project/clang/test/Driver/aarch64-v84a.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-v84a.c`
Purpose: driver test for `-march=armv8.4a` normalization, again across endian modes. Key configuration is the `GENERICV84A` / `GENERICV84A-BE` prefixes asserting `+v8.4a` and `+neon`. Integration role: protects incremental Arm ISA-version support in the driver; study note: this family is useful for diffing when a new architecture level is added.
