# Research: sources/linux/include/linux/assoc_array_priv.h

## Purpose
This header defines private node, shortcut, edit, and tagged-pointer helpers for the kernel associative array implementation.

## Important APIs and Data Structures
Constants define a fan-out of sixteen slots and derive level/chunk masks from that. `struct assoc_array_node` stores a back pointer, parent slot, slot array, and branch leaf count. `struct assoc_array_shortcut` stores compressed path metadata and an index-key tail. `struct assoc_array_edit` records preallocated metadata, leaf pointers, excised subtrees, count adjustments, backpointer updates, slot updates, parent-slot updates, and a segment cache. Tagged pointer helpers test and convert leaf, node, and shortcut pointers using low-bit type/subtype tags.

## Control Flow
Implementation code uses the tagged pointer helpers to navigate slots without dereferencing every pointer to discover its kind. Edits accumulate all pointer/count/backpointer mutations before being applied, allowing allocation and tree surgery to be separated from publication.

## Dependencies
It is compiled only under `CONFIG_ASSOCIATIVE_ARRAY` and includes `linux/assoc_array.h`. It relies on pointer alignment leaving low bits available for tags and on `ilog2()`/`BITS_PER_LONG` definitions in normal kernel include contexts.

## Integration Points
This is not a public consumer API; it integrates the associative array implementation files with their public declarations. It supports RCU-managed edit lifetimes through `struct rcu_head` in `assoc_array_edit`.

## Risks
Low-bit pointer tagging assumes leaf and metadata pointers are sufficiently aligned. Incorrect type conversion can produce invalid pointers and memory corruption. Edit structures contain many deferred mutations, so partial application or reuse would be dangerous.

## Test and Build Signals
Build signals require associative array implementation compilation. Runtime signals include successful trie path compression, shortcut expansion/removal, RCU-safe deletion, correct leaf counts after edits, and stress tests with colliding key prefixes.
