# Research: sources/linux/kernel/rcu/Makefile

## Purpose

`Makefile` selects RCU subsystem objects for the kernel build and adjusts instrumentation/diagnostic compiler settings for this directory.

## Important APIs and Data Structures

- `KCOV_INSTRUMENT := n` disables KCOV instrumentation for RCU sources.
- `KBUILD_CFLAGS += -g -fno-omit-frame-pointer` is added when `CONFIG_KCSAN=y`.
- Always-built objects: `update.o` and `sync.o`.
- Conditional objects: `srcutree.o`, `srcutiny.o`, `rcutorture.o`, `rcuscale.o`, `refscale.o`, `tree.o`, `tiny.o`, and `rcu_segcblist.o`.

## Control Flow

Kbuild includes this file while descending into `kernel/rcu`. It always builds the shared update/synchronization code, then appends implementation, SRCU, test, and helper objects according to Kconfig symbols.

## Dependencies

Object selection depends on `CONFIG_TREE_SRCU`, `CONFIG_TINY_SRCU`, `CONFIG_RCU_TORTURE_TEST`, `CONFIG_RCU_SCALE_TEST`, `CONFIG_RCU_REF_SCALE_TEST`, `CONFIG_TREE_RCU`, `CONFIG_TINY_RCU`, `CONFIG_RCU_NEED_SEGCBLIST`, and `CONFIG_KCSAN`.

## Integration Points

The file is the bridge between RCU Kconfig choices and compiled code. It ensures segmented callback list support is linked when tree RCU, tree SRCU, or generic Tasks RCU require it.

## Risks

Wrong conditional object selection can create missing symbols or include incompatible implementations together. Disabling KCOV is intentional because coverage in these files is nondeterministic and not directly syscall-input-driven. KCSAN-specific frame-pointer/debug flags affect generated code and diagnostics.

## Test and Build Signals

Build signals are visible in `make V=1` output or object lists: tree builds include `tree.o`, tiny builds include `tiny.o`, selected SRCU flavor includes exactly its object, and RCU scale/torture/refscale modules appear only with matching tristates. KCSAN builds should show the extra CFLAGS for this directory.
