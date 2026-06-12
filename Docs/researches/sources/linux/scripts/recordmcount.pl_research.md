# Research: sources/linux/scripts/recordmcount.pl

## Purpose
`recordmcount.pl` is the older Perl implementation for generating `__mcount_loc` in relocatable object files. It parses tool output, creates a temporary assembly file containing mcount call-site references, compiles it, and links it back into the input object.

## Important APIs/Data Structures
Inputs are twelve positional arguments: architecture, endian, bit width, tool paths, module flag, and input object. Key data structures are `%text_sections`, `%text_section_prefixes`, `%locals`, `%weak`, `%convert`, `@offsets`, `$ref_func`, and architecture-specific regex variables for sections, functions, and mcount relocations. `update_funcs()` emits the pending `.long`, `.quad`, `.xword`, or `.dword` records.

## Control Flow
The script normalizes architecture settings, configures command-line flags and regexes, scans `nm` output for local and weak functions, scans `objdump -hdr` output for text sections and mcount call sites, emits a temporary `.s` file if needed, compiles it, and links it into the original object. If local functions were used as references, it globalizes them before linking and localizes them afterward.

## Dependencies
It depends on Perl, `nm`, `objdump`, `objcopy`, `cc`, `ld`, `rm`, and `mv`. It relies on stable architecture-specific disassembly and relocation text.

## Integration Points
Kbuild can use this as a recordmcount path for supported architectures. Its output section is consumed by ftrace after final link, like the C implementation.

## Risks
Regex parsing of tool output is fragile. Weak symbols must not be used as reference bases, local symbol conversion can perturb objects if interrupted, and temporary files live beside the target object. Architecture support is explicit and incomplete.

## Test/Build Signals
Failure usually appears as script exit, tool error, or duplicate `__mcount_loc` detection. Build validation should cover the arch-specific regexes and confirm final objects contain a single `__mcount_loc`.
