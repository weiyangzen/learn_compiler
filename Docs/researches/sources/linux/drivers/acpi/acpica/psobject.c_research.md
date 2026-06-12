# Research: sources/linux/drivers/acpi/acpica/psobject.c

## Purpose
`psobject.c` manages the lifecycle of parse ops as AML is turned into an ACPICA parse tree. It fetches and classifies AML opcodes, builds named operations, attaches new ops into the current parse tree, and completes or unwinds parse objects as callbacks and control exceptions drive parsing forward.

## Important APIs/Data Structures
- `acpi_ps_create_op()` is the main constructor for parse objects from AML.
- `acpi_ps_build_named_op()` performs the special handling needed for named AML opcodes that interact with the namespace.
- `acpi_ps_complete_op()` and `acpi_ps_complete_final_op()` close out one op or the remaining scope stack after parsing finishes or errors out.
- The private `acpi_ps_get_aml_opcode()` helper peeks the next AML opcode and loads `walk_state->opcode` plus `walk_state->op_info`.
- Core state lives in `struct acpi_walk_state`, `union acpi_parse_object`, and opcode descriptors from `struct acpi_opcode_info`.

## Control Flow
- Opcode fetch peeks AML, classifies the opcode via `acpi_ps_get_opcode_info()`, and advances the AML pointer by one or two bytes unless the opcode should be treated as raw data or a parse-continue case.
- For named opcodes, `acpi_ps_build_named_op()` parses all pre-name operands, asks the descending callback to resolve or create the namespace object, then appends accumulated unnamed arguments under the final named op.
- For non-named opcodes, `acpi_ps_create_op()` allocates a parse object, appends it to the current parent scope, marks target operands when required, and invokes the descending callback.
- Completion paths decrement scope argument counts, react differently to `AE_CTRL_TRANSFER`, loop-control statuses, termination, and generic failures, and can remove partially created namespace regions or parse subtrees during unwinding.

## Dependencies
- Includes parser, AML-code, convert, and namespace headers.
- Depends on `psparse.c` for status transitions, `pstree.c` for argument attachment, `psscope.c` for scope popping, and namespace cleanup helpers for failure cases involving regions.
- Uses callback hooks supplied by dispatcher/walk-state setup rather than hard-coding semantic actions.

## Integration Points
- This file is the parser’s object-construction bridge between raw AML decoding and dispatcher-managed namespace/interpreter actions.
- Named-op processing is central to table load passes because that is where namespace objects are entered or resolved.
- Failure cleanup for region/data-region objects protects the namespace from partially constructed nodes when parse/execution errors occur.

## Risks
- Callback-driven state transitions are complex: parse-pending, method-call transfer, and module-level error recovery all depend on exact status handling.
- Target-operand marking depends on opcode metadata and parent arg counts; metadata drift can cause wrong interpreter semantics later.
- Error unwinding touches both parse-tree memory and namespace nodes, so ownership mistakes can leave dangling nodes or leak parse ops.

## Test/Build Signals
- Strong trace/debug coverage exists around opcode creation and completion, reflecting that this is parser core infrastructure.
- The file contains ASL-compiler-specific compatibility branches, so behavior differs slightly across build configurations.
- No self-tests are present; regressions typically surface as malformed parse trees, failed namespace loading, or broken method execution.
