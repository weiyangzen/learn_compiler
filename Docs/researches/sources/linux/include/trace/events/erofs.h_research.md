# Research: sources/linux/include/trace/events/erofs.h

## Purpose
This header defines `erofs` tracepoints for EROFS lookup, inode fill, folio read, readahead, and logical-to-physical block mapping. The events focus on filesystem identity, inode node IDs, page indexes, map flags, and map results.

## Important APIs/data structures
Tracepoints use `struct inode`, `struct dentry`, `struct folio`, and `struct erofs_map_blocks`. Helper macros print device major/minor pairs, EROFS nid values, file type (`FILE` or `DIR`), map request flags (`FIEMAP`, `READMORE`, `FINDTAIL`), and map-result flags (`M`, `I`, `T`, `P`, `R`). Events are `erofs_lookup`, `erofs_fill_inode`, `erofs_read_folio`, `erofs_readahead`, `erofs_map_blocks_enter`, and `erofs_map_blocks_exit`.

## Control flow
Lookup records parent nid, dentry name, and lookup flags. Inode fill records nid plus on-disk block and offset from `erofs_iloc()`. Read and readahead events snapshot folio/page indexes, raw mode, directory status, and uptodate state. The map enter/exit pair records logical address and length before mapping, then physical address, physical/logical lengths, map flags, and return code after mapping.

## Dependencies
The header includes `<linux/tracepoint.h>` and `<linux/fs.h>`, forward-declares `struct erofs_map_blocks`, and relies on EROFS macros/types such as `EROFS_I()`, `erofs_nid_t`, `erofs_blk_t`, `erofs_off_t`, `erofs_blknr()`, `erofs_blkoff()`, `erofs_iloc()`, and `EROFS_MAP_*`.

## Integration points
The events integrate with EROFS directory lookup, inode loading, folio read/readahead, and block mapping paths. The map enter/exit pair is especially useful for correlating FIEMAP, compressed tail/fragment, metadata, and partial mapping behavior.

## Risks
Because this is a trace header, field access must match EROFS internal definitions supplied by the includer. Map output is only as accurate as the `struct erofs_map_blocks` state at the trace call site. Dynamic string capture of dentry names assumes the dentry is valid through assignment.

## Test/build signals
Build EROFS with tracing enabled to validate type and macro visibility. Runtime signals include enabling `erofs:*`, mounting an EROFS image, performing path lookup, reading files/directories, readahead, and FIEMAP or mapping-heavy workloads. Enter/exit event pairs should show consistent logical ranges and useful return codes.
