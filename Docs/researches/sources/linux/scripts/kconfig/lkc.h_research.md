# Research: sources/linux/scripts/kconfig/lkc.h

## Purpose
`lkc.h` is the main public include for Kconfig host-tool implementation files. It pulls in expression definitions, generated prototypes, parser/lexer declarations, string-builder utilities, menu APIs, and symbol APIs.

## Important APIs/Data Structures
- `CONFIG_prefix()` and the `CONFIG_` macro resolve the emitted symbol prefix from the `CONFIG_` environment variable or default prefix.
- Parser/lexer declarations include `yylineno`, `zconfdump()`, `zconf_starthelp()`, `zconf_fopen()`, `zconf_initscan()`, `zconf_nextfile()`, and `yylex()`.
- `struct gstr` and its helpers provide dynamically built strings for help and expression output.
- Menu traversal uses `menu_next()`, `menu_for_each_sub_entry`, and `menu_for_each_entry`.
- Public menu and symbol APIs are declared for front ends and core modules.

## Control Flow
The header defines inline helpers and traversal macros. Runtime flow is delegated to parser, menu, symbol, expression, and confdata modules. Front ends generally include this header, call `conf_parse()`, call `conf_read()`, traverse `rootmenu`, mutate symbols, and save through confdata APIs.

## Dependencies
It depends on `expr.h`, `lkc_proto.h`, standard headers, and environment variables such as `CONFIG_` and `SRCTREE`. Implementations linked with this contract must provide parser, lexer, util, menu, symbol, and confdata functions.

## Integration Points
This file is the common integration surface for `mconf.c`, `gconf.c`, parser code, and core Kconfig modules. It bridges generated parser prototypes with manually maintained menu/symbol/confdata APIs.

## Risks
Because `CONFIG_` is redefined through an inline environment-sensitive macro, consumers must not assume it is a compile-time constant. Adding or changing prototypes here can expose internal APIs unintentionally. Traversal macros depend on a correctly finalized `rootmenu`.

## Test/Build Signals
All Kconfig host tools compiling is the primary signal. Runtime signals include correct prefixing when `CONFIG_` is overridden, correct menu traversal from `rootmenu`, and successful help/search string generation through `struct gstr`.
