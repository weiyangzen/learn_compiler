# Research: sources/linux/include/linux/kho_radix_tree.h

## Purpose
This header exposes a KHO-oriented radix tree API for tracking preserved physical pages and page orders across kexec transitions.

## Important APIs/Data Structures
`struct kho_radix_tree` contains a root `struct kho_radix_node *` and mutex protecting tree structure and root pointer. `kho_radix_tree_walk_callback_t` receives physical addresses and orders during traversal. Public operations are `kho_radix_add_page()`, `kho_radix_del_page()`, and `kho_radix_walk_tree()`.

## Control Flow
Client code allocates/initializes the tree, calls add/delete as pages become preserved or released, and walks the tree to emit or consume preserved page state. When `CONFIG_KEXEC_HANDOVER` is disabled, add/walk return `-EOPNOTSUPP` and delete is a no-op.

## Dependencies
It depends on error codes, mutex types, Linux integer types, and the ABI radix node layout from `include/linux/kho/abi/kexec_handover.h`.

## Integration Points
The tree is used by KHO memory tracking and any subsystem that needs a compact preserved-page set. It is separated from the ABI layout while relying on the ABI node definitions.

## Risks
Clients own root allocation/lifetime and mutex initialization; misuse can leak nodes or race tree mutation. Disabled-build stubs can hide missing runtime support unless callers check errors.

## Test/Build Signals
Tests should cover add/delete idempotence, multiple page orders, walk ordering/coverage, mutex-protected concurrent access, and `CONFIG_KEXEC_HANDOVER=n` error handling.
