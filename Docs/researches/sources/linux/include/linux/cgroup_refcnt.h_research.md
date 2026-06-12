# Research: sources/linux/include/linux/cgroup_refcnt.h

## Purpose
Provides the implementation body for cgroup subsystem-state reference helpers, parameterized by macros from `cgroup.h` so the same definitions can be inline or exported/debug wrappers.

## Important APIs/Data Structures
- `css_get()` and `css_get_many()` increment percpu refs unless `CSS_NO_REF` is set.
- `css_tryget()` attempts a live reference.
- `css_tryget_online()` attempts a reference only if the css is online.
- `css_put()` and `css_put_many()` release references.
- `CGROUP_REF_FN_ATTRS` and `CGROUP_REF_EXPORT()` are supplied by the includer.

## Control Flow
Reference acquisition checks whether the css uses normal refs, then calls percpu-ref helpers. Online acquisition additionally tests `CSS_ONLINE`. Put paths skip no-ref csses and release through percpu refs.

## Dependencies
This file is intentionally included from `cgroup.h` and assumes `struct cgroup_subsys_state`, `CSS_NO_REF`, `CSS_ONLINE`, and percpu-ref APIs are already visible.

## Integration Points
All cgroup/css lifetime accessors in `cgroup.h` build on these helpers, including `cgroup_get()`, `cgroup_put()`, `task_get_css()`, and controller state access.

## Risks
This is not a standalone header pattern; including it without expected macros/types will fail. Reference misuse can produce use-after-free or leaks. `css_tryget_online()` can fail for exiting tasks associated with offline csses, so callers must choose the right helper.

## Test/Build Signals
Build signals include macro/type availability errors. Runtime validation should cover no-ref csses, online/offline transitions, try-get failure, many-ref operations, debug ref builds, and RCU-delayed destruction races.
