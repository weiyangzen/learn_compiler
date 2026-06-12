# Research: sources/linux/drivers/acpi/acpica/acconvert.h

## Purpose
`acconvert.h` declares the ASL-to-ASL+ comment-conversion support used by the ACPICA compiler/disassembler toolchain. It provides the interfaces that capture comments during parsing, attach them to parse objects, and re-emit them during disassembly or conversion.

## Important APIs/Data Structures
- Comment-state constants such as `ASL_COMMENT_STANDARD`, `ASLCOMMENT_INLINE`, and AML-side print categories such as `AML_COMMENT_END_NODE`.
- Parser-side capture hooks: `cv_process_comment()`, `cv_process_comment_state()`, `cv_capture_comments()`, `cv_capture_comments_only()`, `cv_transfer_comments()`.
- Comment storage helpers: `cv_comment_node_calloc()`, `cv_add_to_comment_list()`, `cv_place_comment()`.
- Disassembly/output helpers: `cg_write_aml_comment()`, `cv_print_one_comment_type()`, `cv_close_paren_write_comment()`, `cv_switch_files()`.
- File-tracking helpers: `cv_init_file_tree()`, `cv_filename_exists()`, `cv_file_has_switched()`.

## Control Flow
The intended flow is parse-time capture followed by output-time emission. The parser notices comment state transitions, allocates comment nodes, associates them with parse objects or file nodes, and later the converter/disassembler reads those attachments back to reproduce comments at structurally correct positions.

## Dependencies
Everything here is gated by `ACPI_ASL_COMPILER`. The declarations depend on parse objects, parse state, walk state, `struct acpi_comment_node`, and `struct acpi_file_node`, all of which come from ACPICA internal compiler/disassembler structures.

## Integration Points
This header integrates with the ASL parser, the ASL/ASL+ converter, and the AML disassembly emitter. It is also tied to file-include tracking, which matters when output spans multiple original input files.

## Risks
Comment preservation is structurally fragile. Off-by-one parse associations, file-switch bookkeeping mistakes, or incorrect comment-type selection can produce valid AML/ASL transformations with degraded or misplaced source comments, which is difficult to catch with pure semantic tests.

## Test/Build Signals
The strongest signal is successful compiler/disassembler builds with `ACPI_ASL_COMPILER` enabled. Runtime validation is output quality: preserved inline comments, block comments, and include-boundary comments in converted ASL.
