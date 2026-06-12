# Research: sources/linux/fs/nilfs2/page.h

## Purpose

`page.h` declares NILFS-specific buffer-head state bits and page/buffer helper APIs implemented by `page.c`. It is the public contract for code that needs to identify NILFS node, volatile, checked, redirected, or allocated buffer states.

## Important APIs/Data Structures

- NILFS buffer state bits extend `BH_PrivateStart`:
  - `BH_NILFS_Allocated`
  - `BH_NILFS_Node`
  - `BH_NILFS_Volatile`
  - `BH_NILFS_Checked`
  - `BH_NILFS_Redirected`
- `BUFFER_FNS()` generates accessor and mutator helpers for node, volatile, checked, and redirected states.
- Declared helper APIs include buffer grabbing, forgetting, copying, clean-buffer detection, folio diagnostics, dirty-page copying, copy-back, dirty clearing, clean-buffer counting, and uncommitted-extent lookup.
- `NILFS_FOLIO_BUG(folio, m, a...)` prints folio diagnostics through `nilfs_folio_bug()` and then triggers `BUG()`.

## Control Flow

Other NILFS files include this header when they need to tag buffers during bmap/segment activity or operate on dirty folios. The generated buffer helpers wrap kernel buffer-state operations, while the declared functions perform the heavier folio iteration and state transitions in `page.c`.

## Dependencies

The header includes Linux buffer-head infrastructure and the listed `nilfs.h`. It relies on kernel buffer flag numbering starting at `BH_PrivateStart` for filesystem-private bits.

## Integration Points

- `page.c` implements the declared helpers.
- `segment.c` uses clean-buffer tests, dirty-clearing, and NILFS buffer state bits while collecting and completing log writes.
- `mdt.h` includes this header so metadata-file code can use buffer/page helpers.
- `segbuf.c` and recovery paths rely on buffer folio state and CRC/data copy behavior defined by these helper contracts.

## Risks

- Filesystem-private buffer bits must not overlap other users of the same buffer heads.
- Generated helper names become part of the internal API; renaming or reordering bits would affect segment construction and metadata operations.
- `NILFS_FOLIO_BUG()` ignores the message arguments and always calls `BUG()` after printing generic folio state, making it unsuitable for recoverable validation.

## Test/Build Signals

- Build success validates buffer flag names and generated helper declarations against the kernel buffer-head API.
- Runtime signals include correct identification of NILFS node buffers during segment completion and proper handling of volatile/redirected buffers during copy and writeback.
- Debug signals include `nilfs_folio_bug()` output when page-cache invariants fail.
