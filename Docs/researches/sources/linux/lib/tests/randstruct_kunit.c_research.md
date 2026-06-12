# Research: sources/linux/lib/tests/randstruct_kunit.c

## Purpose
This file validates `CONFIG_RANDSTRUCT` struct layout randomization and verifies that named initializers still assign the intended fields after randomization.

## Important APIs/Data Structures
- `DO_MANY_MEMBERS` generates eight repeated members and matching enum values.
- `struct randstruct_shuffled` uses `__randomize_layout`; `struct randstruct_untouched` is the baseline.
- Function-pointer-only structs test implicit randomization, while mixed and contained structs test nested layout behavior.
- Helper macros count offset mismatches and compare initialized field values.

## Control Flow
Suite init skips all cases unless `CONFIG_RANDSTRUCT` is enabled. Layout tests compare offsets between untouched and shuffled variants, expecting identical layouts for same-type comparisons and at least one mismatch for randomized pairs. The deep function-pointer case skips under Clang due to a documented compiler issue. Initializer tests instantiate shuffled and unshuffled variants using named and compound initializers, then verify values and function pointers match semantically.

## Dependencies
The file depends on KUnit, randstruct compiler plugin/attribute support, `offsetof`, module metadata, and compiler/Kconfig detection for Clang and `CONFIG_RANDSTRUCT`.

## Integration Points
The suite registers as `randstruct`. It integrates with compiler-assisted kernel hardening and checks that randomized layouts remain compatible with designated initializers.

## Risks
Randomization is probabilistic; the test treats zero mismatches between randomized and baseline layouts as "unlucky or broken." Clang currently skips one deep function-pointer scenario. If member sets or alignment change, expected mismatch counts and initializer assumptions may need review.

## Test/Build Signals
Passing requires `CONFIG_RANDSTRUCT=y` for execution; otherwise the suite skips. Successful runs show randomized layout mismatches where expected and no value mismatches in initializer checks.
