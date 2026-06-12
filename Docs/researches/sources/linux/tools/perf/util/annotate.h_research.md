# Research: sources/linux/tools/perf/util/annotate.h

## Purpose
This header declares the public annotation data model and APIs used across perf. It defines options, per-line and per-symbol annotation structures, sample and cycle histograms, output callbacks, operand-location structures, disassembler selection, typed-data entry points, and basic-block interfaces.

## Important APIs/data structures
Key structures are `annotation_options`, `annotation_data`, `annotation_line`, `disasm_line`, `annotation_write_ops`, `annotation_print_data`, `sym_hist`, `cyc_hist`, `annotated_source`, `annotated_branch`, `annotation`, `annotated_op_loc`, `annotated_insn_loc`, `annotated_item_stat`, and `annotated_basic_block`. Key functions include sample accounting, symbol annotation, tty/printf output, option initialization/configuration, operand location extraction, data-type lookup, PC-relative calculation, basic-block extraction, branch-counter formatting, and debuginfo cache cleanup.

## Control flow
The header itself declares contracts rather than executing logic. It establishes how annotation state hangs off `struct symbol` via `symbol__annotation()`, how callers obtain histograms and per-offset samples, how output backends write annotation lines through callbacks, and how instruction operands are normalized into source/target `annotated_op_loc` records.

## Dependencies
It includes Linux list/rbtree/types support, perf symbol configuration, mutexes, sparkline support, hashmaps, disassembly, branch, and evsel headers. Several larger types are forward-declared to keep dependencies manageable.

## Integration points
This header is included by core annotation code, architecture-specific annotation files, data-type annotation, UI output, and callers that account samples or request annotated display. `annotate-data.h` builds on its operand and disassembly types.

## Risks
Many structures are shared ABI-like contracts inside perf; field changes can affect disassemblers, UI, data typing, and architecture plugins simultaneously. `symbol__annotation()` relies on symbol-private storage layout configured elsewhere through `symbol_conf.priv_size`. The `annotation_options` global means option changes can affect all annotation output. Flexible arrays in `annotation_line` require exact allocation sizing by producers.

## Test/build signals
Build coverage across all annotation users is essential because this header couples many subsystems. Runtime signals include successful symbol annotation, output rendering, sample accounting, data-type lookup, and branch/cycle reporting. Structure changes should be validated with address sanitizer or similar memory checks because allocation-size mistakes around flexible arrays are easy to miss.
