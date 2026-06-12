# Research: sources/linux/lib/test_static_keys.c

## Purpose

`test_static_keys.c` validates Linux static-key and static-branch behavior for both legacy and modern APIs. It checks internal keys and external keys exported by `test_static_key_base.c`, including initial states, branch helper return values, and behavior after repeated inversion.

## Important APIs and Data Structures

- Legacy keys: `struct static_key old_true_key` and `old_false_key`.
- New keys: `DEFINE_STATIC_KEY_TRUE(true_key)` and `DEFINE_STATIC_KEY_FALSE(false_key)`.
- External keys: `base_old_*`, `base_inv_old_*`, `base_true_key`, `base_inv_true_key`, `base_false_key`, and `base_inv_false_key`.
- `struct test_key` records the expected initial state, the underlying `struct static_key *`, and a generated branch-test function.
- `test_key_func()` creates tiny wrappers around `static_key_true()`, `static_key_false()`, `static_branch_likely()`, and `static_branch_unlikely()`.

## Control Flow

`test_static_key_init()` builds a table of expected key states. `verify_keys()` first checks that `static_key_enabled()` and the associated branch helper agree with the expected initial state. `invert_keys()` toggles each unique key once, avoiding duplicate toggles for entries that test both likely and unlikely wrappers on the same key. The module then verifies the inverted state, toggles back, and verifies the original state again. Any mismatch returns `-EINVAL`.

## Dependencies

The module depends on `<linux/module.h>` and `<linux/jump_label.h>`. It also has a runtime symbol dependency on `test_static_key_base.c` for the `base_*` external keys.

## Integration Points

This test crosses a module boundary by exercising exported static keys from the base module. It integrates with the jump-label subsystem and validates the API contract for both old `static_key_*` calls and newer `static_branch_*` calls.

## Risks

The external-key expectations depend on `test_static_key_base.c` having already inverted the `base_inv_*` keys during its initialization. Loading the modules out of order or changing base-module state setup will cause failures. Because static keys patch branch sites, architecture-specific jump-label issues may appear as branch-helper mismatches.

## Test and Build Signals

Successful load returns `0`. Any failed state or branch validation returns `-EINVAL`. A correct run requires the base module symbols to resolve; unresolved symbols or incorrect post-init key states are immediate integration failures.
