# Research: sources/linux/drivers/of/overlay.c

## Purpose
`overlay.c` implements runtime application and removal of devicetree overlays. It converts an unflattened overlay tree into an `of_changeset`, applies that changeset to the live tree, tracks applied overlays by id, enforces removal ordering, and broadcasts overlay lifecycle notifications.

## Important APIs/data structures
Public APIs exported from this file are `of_overlay_notifier_register()`, `of_overlay_notifier_unregister()`, `of_overlay_fdt_apply()`, `of_overlay_remove()`, and `of_overlay_remove_all()`. The file also exposes `of_overlay_mutex_lock()` and `of_overlay_mutex_unlock()` for resolver/application serialization.

The main local structures are `struct target`, `struct fragment`, and `struct overlay_changeset`. `struct target` records the live or newly created node currently receiving overlay content. `struct fragment` pairs a fragment's `__overlay__` node with its target live node. `struct overlay_changeset` owns the overlay id, list linkage, copied FDT memory, unflattened overlay memory, fragment array, symbol-fragment marker, notification state, and the underlying `struct of_changeset`.

Global state includes `ovcs_list`, `ovcs_idr`, `overlay_notify_chain`, `of_overlay_phandle_mutex`, and sticky `devicetree_state_flags` bits. Once apply/revert recovery fails, later overlay operations are refused because the live tree state is considered suspect.

## Control flow
The apply path starts in `of_overlay_fdt_apply()`. It validates the FDT header and size, allocates an `overlay_changeset`, assigns an id, copies and aligns the FDT, unflattens it, then calls `of_overlay_apply()` under both the overlay phandle mutex and `of_mutex`.

`of_overlay_apply()` resolves overlay phandles via `of_resolve_phandles()`, initializes fragments with `init_overlay_changeset()`, sends `OF_OVERLAY_PRE_APPLY`, builds changeset entries, applies them, sends changeset-entry notifications, then sends `OF_OVERLAY_POST_APPLY`. Failure during changeset apply can trigger revert recovery; failure of that recovery marks the devicetree corrupt.

`init_overlay_changeset()` scans the overlay root for fragment nodes containing `__overlay__`, resolves each target with either `target` phandle or `target-path`, and optionally appends a final `__symbols__` fragment targeting the live `/__symbols__` node. `build_changeset()` walks fragments and delegates to `build_changeset_next_level()`, `add_changeset_node()`, and `add_changeset_property()` to create attach/add/update entries. Symbol properties are duplicated through `dup_and_fixup_symbol_prop()` so paths point into the live tree target paths.

The removal path starts in `of_overlay_remove()`. It resolves the id, checks the overlay is topmost by comparing affected nodes against later overlays, sends `OF_OVERLAY_PRE_REMOVE`, reverts changeset entries, sends entry revert notifications, clears the caller's id, sends `OF_OVERLAY_POST_REMOVE`, and frees overlay memory. `of_overlay_remove_all()` removes from tail to head so topmost ordering is preserved.

## Dependencies
This file depends on OF core types and helpers from `<linux/of.h>`, FDT unflattening from `<linux/of_fdt.h>`, libfdt validation, `struct of_changeset` helpers from OF private interfaces, notifier chains, IDR allocation, mutexes, and node/property allocation helpers such as `__of_node_dup()` and `__of_prop_dup()`.

## Integration points
`resolver.c` is a direct prerequisite because `of_overlay_apply()` calls `of_resolve_phandles()` before fragment processing. `platform.c` observes dynamic OF reconfiguration to create and destroy devices for overlay-added or removed nodes. `unittest.c` and `overlay_test.c` exercise the exported apply/remove and notifier behavior. The exported notifier API allows external code to observe overlay phases but warns not to retain overlay node pointers beyond post-remove.

## Risks
The overlay state is order-sensitive: an older overlay cannot be removed while a later overlay overlaps its nodes. Partial apply or revert failure can leave global sticky corruption flags that block future operations. Symbol fixup depends on valid paths and a live `/__symbols__` node when symbols are present. Updating existing `#address-cells` or `#size-cells` to a different value is rejected. Property updates on non-overlay nodes can produce intentional memory-leak warnings because removal cannot safely free memory that was not created as overlay-owned.

There are also several memory-ownership subtleties: overlay FDT memory must persist because unflattened nodes point into it, overlay notifiers must not retain freed pointers, and failure paths after partial apply intentionally leave cleanup to the caller through possible `of_overlay_remove()`.

## Test/build signals
`overlay_test.c` provides KUnit coverage for `of_overlay_apply_kunit()` cleanup and platform-device creation. `unittest.c` has broad runtime overlay coverage including apply/revert, stacked overlay removal, notifier error propagation, bad phandles, bad symbols, duplicate node/property changes, GPIO/I2C overlays, and PCI overlay population. `unittest-data/Makefile` builds overlay `.dtbo` fixtures and static fdtoverlay build tests. Compile-time behavior is gated by `CONFIG_OF_OVERLAY`, `CONFIG_OF_DYNAMIC`, `CONFIG_OF_ADDRESS`, and related bus/provider options.
