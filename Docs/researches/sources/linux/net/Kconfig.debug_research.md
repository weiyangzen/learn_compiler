# Research: sources/linux/net/Kconfig.debug

## Purpose
`net/Kconfig.debug` defines networking debug options. These options add reference tracking, extra sanity checks, or lock-debug scaffolding to the networking stack.

## Important APIs and Data Structures
The file defines four Kconfig symbols: `NET_DEV_REFCNT_TRACKER`, `NET_NS_REFCNT_TRACKER`, `DEBUG_NET`, and `DEBUG_NET_SMALL_RTNL`. The first two select `REF_TRACKER` and depend on stack trace support. `DEBUG_NET_SMALL_RTNL` selects `PROVE_LOCKING`.

## Control Flow
All entries depend on debug-capable kernel configurations and `NET`. Enabling the refcount trackers compiles additional tracking for net device or net namespace references. Enabling `DEBUG_NET` adds generic networking sanity checks. Enabling `DEBUG_NET_SMALL_RTNL` temporarily adds per-netns mutex acquisition in RTNL scopes during a conversion period.

## Dependencies
Dependencies are `DEBUG_KERNEL`, `STACKTRACE_SUPPORT`, `NET`, and `LOCK_DEBUGGING_SUPPORT` depending on the option. The file expects the broader debug Kconfig tree to source it.

## Integration Points
These symbols are consumed across networking code to include debug-only reference tracking and assertions. The RTNL option interacts with rtnetlink and net namespace locking work.

## Risks
The help text explicitly notes memory and CPU costs for reference tracking and extra locking overhead for `DEBUG_NET_SMALL_RTNL`. Enabling these in performance-sensitive configurations can distort timing-sensitive network behavior.

## Test and Build Signals
Useful signals are debug builds with each option enabled, lockdep coverage for `DEBUG_NET_SMALL_RTNL`, and ensuring non-debug builds do not select these features accidentally.
