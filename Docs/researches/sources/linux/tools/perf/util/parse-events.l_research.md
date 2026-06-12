# Research: sources/linux/tools/perf/util/parse-events.l

## Purpose
`parse-events.l` is the reentrant flex lexer for perf event syntax. It tokenizes event names, PMU config terms, raw encodings, memory breakpoint syntax, modifiers, quoted names, driver config terms, and parser entry tokens.

## Important APIs/data structures
The scanner uses flex options for reentrancy, bison bridge values, bison locations, and prefix `parse_events_`. Helper functions fill `YYSTYPE` values for numbers, strings, quoted strings, driver config strings, static term tokens, and parsed modifier bitsets. Start conditions include `event`, `config`, and `mem`. Token names such as `PE_EVENT_NAME`, `PE_NAME`, `PE_RAW`, `PE_TERM`, `PE_MODIFIER_EVENT`, `PE_MODIFIER_BP`, and `PE_DRV_CFG_TERM` match the bison grammar.

## Control flow
On first invocation, the scanner consults `parse_events_state->stoken` and returns either `PE_START_EVENTS` or `PE_START_TERMS`, switching into the right lexical state. In event state, it rewinds whole event substrings so bison can set default names while still parsing internals. In config state, it recognizes static term names and user terms between slashes. In mem state, it disambiguates breakpoint modifiers and length syntax from normal event modifiers/config separators.

## Dependencies
It depends on `parse-events.h`, generated bison declarations, errno/stdlib/stdio, and flex-generated scanner APIs such as `parse_events_get_text`, `parse_events_get_lval`, and column tracking.

## Integration points
The lexer feeds `parse-events.y` and writes semantic values consumed by grammar actions that call `parse-events.c` helpers. It must stay in sync with `parse_events__term_type_str` in `parse-events.c` when static config terms are added.

## Risks
Lexical ambiguity is significant: `/` can introduce config terms or breakpoint length, `:` can mean tracepoint separator or breakpoint modifier, and modifiers share compact single-letter syntax. The `REWIND` macro manipulates scanner state and columns; mistakes affect both parsing and error locations. Quoted-name support is intentionally narrow.

## Test/build signals
Regenerating flex output and running parser tests are required signals. Syntax tests should cover PMU events, grouped events, raw events, `mem:` breakpoints, quoted `name=...`, driver config `@...`, duplicate modifiers, and precise error columns.
