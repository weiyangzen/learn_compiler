# Research: sources/linux/scripts/kconfig/expr.h

## Purpose
`expr.h` defines Kconfig's core symbolic model: tristate values, expression nodes, symbols, properties, menus, and public expression helpers. It is the central contract shared by parser, symbol logic, menu logic, configuration I/O, and all front ends.

## Important APIs/Data Structures
- `enum tristate` defines `no`, `mod`, and `yes`, with `EXPR_OR`, `EXPR_AND`, and `EXPR_NOT` macros encoding tristate algebra.
- `enum expr_type`, `union expr_data`, and `struct expr` define interned expression tree nodes and cached evaluation state.
- `struct symbol` stores symbol name, type, current value, default values, visibility, menus, choice linkage, flags, properties, direct dependencies, reverse dependencies, and implied dependencies.
- `enum prop_type` and `struct property` represent prompts, menus, defaults, selects, implies, ranges, comments, source location, and visibility conditions.
- `enum menu_type` and `struct menu` represent the finalized Kconfig menu tree and per-node source/help/front-end data.
- Public declarations expose expression allocation, transformation, evaluation, containment, printing, and reverse-dependency rendering.

## Control Flow
The header does not execute control flow directly, but its structures define the pipeline. Parser code constructs symbols, properties, and menu nodes. `menu_finalize()` propagates dependencies through these structures. Symbol and expression code calculate values and visibility. Front ends traverse `struct menu` and inspect `struct symbol` and `struct property` to render UI and accept edits.

## Dependencies
The header depends on standard C headers, `list_types.h`, and the hash-list type used by interned symbols and expressions. It forward-declares `struct gstr` for expression printing and exposes global constant symbols `symbol_yes`, `symbol_no`, `symbol_mod`, plus `modules_sym`.

## Integration Points
Every Kconfig C front end and core module includes this header directly or through `lkc.h`. The parser populates fields such as `filename`, `lineno`, `prompt`, `dep`, and `help`; `confdata.c` consumes `SYMBOL_WRITE` and default flags; menu and symbol logic consume property and dependency lists.

## Risks
Because this header is a shared ABI inside the Kconfig host tools, small layout or semantic changes have broad effects. Flag values are bitmasks used across files and default-slot enum values are used as indexes. Choice symbols are represented by `sym->name == NULL`, which is easy to mishandle in generic symbol code.

## Test/Build Signals
Successful compilation of all Kconfig front ends is the first signal because almost every file includes this contract. Behavioral tests should cover symbols with multiple definitions, choices, promptless symbols, menu nodes, selects/implies, ranges, and front-end traversal of `MENU_ROOT` and `MENU_CHANGED` flags.
