# Research: sources/linux/scripts/check-function-names.sh

## Purpose

`check-function-names.sh` rejects object files containing function names that conflict with linker section naming conventions used with `-ffunction-sections`.

## Important APIs and Data Structures

- Input is a single object file path.
- Uses `${NM:-nm}` to list symbols.
- Filters text/weak text symbols with `awk`.
- Rejects names beginning with `startup`, `exit`, `split`, `unlikely`, `hot`, or `unknown` followed by `.` or end-of-name.

## Control Flow

The script validates that the object file exists, extracts candidate function symbols, filters them through a regular expression, and prints one error per bad symbol. It exits nonzero if any prohibited name is found, otherwise exits zero.

## Dependencies

It depends on POSIX shell, `nm`, `awk`, and `grep -E`. The rule is tied to comments and section naming behavior around `TEXT_MAIN` in `include/asm-generic/vmlinux.lds.h`.

## Integration Points

kbuild can run this on object files when checking compatibility with function section layouts. It protects later link stages from ambiguous generated section names.

## Risks

The denylist is intentionally narrow and may need updates if linker script conventions change. Symbol extraction depends on `nm` output format. False positives require renaming functions even if the source-level name was intentional.

## Test and Build Signals

Signals include usage failure for missing input, exit zero for ordinary object files, and clear error lines for objects that define a disallowed function symbol.
