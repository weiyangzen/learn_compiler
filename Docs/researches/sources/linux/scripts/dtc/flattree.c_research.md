# Research: sources/linux/scripts/dtc/flattree.c

## Purpose
`flattree.c` converts between dtc's live tree representation (`struct dt_info`, `struct node`, `struct property`) and flattened device tree blobs or assembly output. It is the serialization/deserialization bridge used by dtc when writing `.dtb`/assembly and when reading an existing binary blob back into the compiler's internal tree.

## Important APIs/Data Structures
- `dt_to_blob(FILE *f, struct dt_info *dti, int version)` writes a binary FDT blob.
- `dt_to_asm(FILE *f, struct dt_info *dti, int version)` emits assembler that builds the same blob with labels.
- `dt_from_blob(const char *fname)` reads a `.dtb` into `struct dt_info`.
- `struct emitter` abstracts binary versus assembly emission through callbacks for cells, strings, alignment, data, node tags, and property tags.
- `version_table` maps FDT versions 1, 2, 3, 16, and 17 to header size, last compatible version, and feature flags such as `FTF_FULLPATH`, `FTF_STRTABSIZE`, and `FTF_STRUCTSIZE`.
- `struct inbuf` tracks base, limit, and cursor while parsing blob blocks.

## Control Flow
Serialization starts by selecting a `version_info`, recursively flattening nodes through `flatten_tree()`, inserting property names into a shared string table, appending `FDT_END`, flattening reserve entries, and building the header with `make_fdt_header()`. `dt_to_blob()` then concatenates header, aligned reserve map, structure block, string block, and optional padding before writing to the output stream. `dt_to_asm()` follows the same logical tree walk, but emits assembler labels and byte directives rather than accumulating a `struct data` buffer.

Deserialization in `dt_from_blob()` reads and validates magic, total size, offsets, version-dependent string/structure sizes, and memory reservation offset. It initializes `inbuf` readers for the reserve map, structure block, and string table, reads the reserve list, requires an opening `FDT_BEGIN_NODE`, then recursively calls `unflatten_tree()` until the final `FDT_END`.

## Dependencies
- Includes `dtc.h` for live tree types, data-buffer helpers, allocation helpers, global options (`minsize`, `padsize`, `alignsize`, `reservenum`, `quiet`), and FDT endian helpers.
- Includes `srcpos.h` for source-relative blob opening.
- Uses libfdt layout structs and constants from `fdt.h` via dtc headers.
- Relies on `data.c` helpers for buffer growth, alignment, reserve-entry append, and marker-aware data emission.

## Integration Points
- Called by dtc front-end output paths when the selected output format is binary blob or assembler.
- Feeds and consumes live-tree functions from `livetree.c`, especially `build_property()`, `add_property()`, `build_node()`, `add_child()`, and `build_dt_info()`.
- Preserves labels in assembly output, making source labels visible as assembler symbols.
- Detects `__fixups__` or `__local_fixups__` after reading a blob and sets `DTSF_PLUGIN`, connecting binary input to overlay/plugin workflows.

## Risks
- Blob parsing is fatal-on-error via `die()`, so malformed input stops the compiler rather than returning recoverable status.
- Correct alignment differs by FDT version; mistakes around `FTF_VARALIGN`, `FDT_TAGALIGN`, or old full-path node names can make old-version blobs unreadable.
- String table insertion is a linear scan; very large trees with many properties can pay avoidable serialization cost.
- Offsets and sizes are manually checked in several places, but the parser still trusts some version-specific layout assumptions after validation.

## Test/Build Signals
- Build signal: dtc and related host tools compile with this file and libfdt headers.
- Functional signal: compiling DTS to DTB and decompiling back preserves nodes, properties, reserve map, and plugin marker nodes.
- Compatibility signal: output versions 1, 2, 3, 16, and 17 produce headers and alignment accepted by `fdt_check_header()`/`fdt_check_full()`.
- Regression signal: assembly output assembles and exposes expected label symbols for node, property, reserve, and data markers.
