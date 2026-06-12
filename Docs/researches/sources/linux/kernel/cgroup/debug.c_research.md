# Research: sources/linux/kernel/cgroup/debug.c

## Purpose
This file implements the cgroup debug controller. It exposes unstable diagnostic cgroup files for inspecting task counts, css_set membership, cgroup-css links, subsystem state pointers, cgroup masks, and releasability.

## Important APIs and Data Structures
The controller allocates a bare `struct cgroup_subsys_state` in `debug_css_alloc()` and frees it in `debug_css_free()`. Important readers include `debug_taskcount_read()`, `current_css_set_read()`, `current_css_set_refcount_read()`, `current_css_set_cg_links_read()`, `cgroup_css_links_read()`, `cgroup_subsys_states_read()`, `cgroup_masks_read()`, and `releasable_read()`. It registers `debug_legacy_files`, optional v2 `debug_files`, and `debug_cgrp_subsys`.

## Control Flow
Reads lock the relevant live kernfs node when needed, acquire `css_set_lock` for css_set and link traversal, format diagnostic state through seq_file, and release locks before returning. `cgroup_css_links_read()` walks the css_set links for a cgroup, reports task IDs from normal and migrating task lists, and highlights dead css_sets, threaded relationships, and extra references. `enable_debug_cgroup()` is called from boot-parameter handling to enable default-hierarchy debug files and make the controller implicit on v2.

## Dependencies
The file depends on cgroup internal structures, `css_set_lock`, task css_set membership, cgroup kernfs live locking, seq_file output, cgroup name formatting, refcounts, cgroup mask fields, and cgroup task-count helpers.

## Integration Points
The controller plugs into cgroup core through `debug_cgrp_subsys`. In legacy mode it exposes files such as `taskcount`, `current_css_set`, `current_css_set_refcount`, `current_css_set_cg_links`, `cgroup_css_links`, `cgroup_subsys_states`, `cgroup_masks`, and `releasable`. On v2, when enabled, it uses shorter names such as `css_links`, `csses`, and `masks`.

## Risks
This controller intentionally exposes unstable internals, so output format and meaning can change with cgroup core changes. Traversals must hold the right locks because css_sets and cgroup links are highly concurrent. Diagnostic reads can be expensive on large hierarchies and `cgroup_css_links_read()` intentionally limits displayed tasks per css_set.

## Test and Build Signals
Build coverage requires cgroup debug support and cgroup internals. Runtime validation should boot with debug enabled, read each debug file from root and non-root cgroups, create threaded and non-threaded hierarchies, migrate tasks while reading, and verify that dead css_set or extra-reference warnings do not appear unexpectedly.
