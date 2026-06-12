# Research: sources/linux/include/linux/journal-head.h

## Purpose
`journal-head.h` defines the `struct journal_head` wrapper that attaches JBD2 journaling state to a `struct buffer_head`. It isolates buffer journaling metadata from generic filesystem headers.

## Important APIs and Data Structures
It defines `tid_t`, forward-declares `transaction_t`, and declares `struct journal_head`. Fields track the backing buffer, state lock, reference count, journal list type, modified state, frozen/committed data copies, current and next transactions, transaction list links, checkpoint transaction/list links, and optional JBD2 buffer triggers.

## Control Flow
JBD2 attaches a journal head to a buffer, moves it across reserved, metadata, forget, shadow, and checkpoint lists, and updates transaction ownership under the documented locks. Frozen data and committed data buffers preserve stable images for journal IO and allocation safety.

## Dependencies
The header depends on `linux/spinlock.h` and on JBD2 types declared elsewhere. `struct jbd2_buffer_trigger_type` is referenced through pointers and provided by `jbd2.h`.

## Integration Points
`jbd2.h` provides `jh2bh()`, `bh2jh()`, lock helpers, list operations, and journal-head allocation/free APIs. Filesystems indirectly rely on this structure when dirtying metadata through JBD2.

## Risks
Field lock annotations matter: changing transaction pointers or list links under the wrong lock can race commits or checkpointing. The comment warns against bitfield packing with `b_jcount`, because generated 64-bit accesses could clobber racing updates.

## Test/Build Signals
Build signals are JBD2 and buffer-head compilation. Runtime validation comes from journal stress, checkpoint, truncate, revoke, and metadata writeback tests that exercise journal-head transitions and reference counts.
