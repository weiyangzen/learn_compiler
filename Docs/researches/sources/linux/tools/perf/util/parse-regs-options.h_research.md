# Research: sources/linux/tools/perf/util/parse-regs-options.h

## Purpose
`parse-regs-options.h` declares parse-options callbacks for selecting sampled register sets.

## Important APIs/data structures
The header declares `parse_user_regs(const struct option *opt, const char *str, int unset)` and `parse_intr_regs(const struct option *opt, const char *str, int unset)`. `struct option` is provided by subcmd parse-options users.

## Control flow
Command-line option tables reference these callbacks. The callback writes a register bitmask into `opt->value`, using either user-register or interrupt-register semantics.

## Dependencies
It depends on the implementation's perf register APIs and parse-options callback signature.

## Integration points
Perf record-style commands include this header when exposing `--user-regs` or interrupt register options.

## Risks
The API assumes `opt->value` points to a `uint64_t` mask. The header itself cannot enforce that storage type.

## Test/build signals
Build signals are callback signature compatibility. Runtime signals come from record option parsing and sampled register output validation.
