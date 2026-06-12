# Research: sources/linux/tools/lib/symbol/kallsyms.h

## Purpose
Declares kallsyms parsing and type-mapping APIs for tools.

## Important APIs/Data Structures
Defines `KSYM_NAME_LEN` defaulting to 512. Provides inline `kallsyms2elf_binding()` and declarations for `kallsyms2elf_type()`, `kallsyms__is_function()`, and `kallsyms__parse()`.

## Control Flow
Header only; callers supply a callback to `kallsyms__parse()` and use mapping helpers to convert kallsyms type characters to ELF binding/type.

## Dependencies
Includes `elf.h`, `linux/ctype.h`, and `linux/types.h`.

## Integration Points
Shared by symbol consumers in Linux tools that need kernel symbol metadata.

## Risks
Binding helper treats only uppercase `W` as weak and uppercase letters as global. Any new kallsyms type conventions need updates in the C implementation and possibly this header.

## Test/Build Signals
Compile callbacks with the declared signature and validate helper mappings for upper/lowercase text, weak, and object symbols.
