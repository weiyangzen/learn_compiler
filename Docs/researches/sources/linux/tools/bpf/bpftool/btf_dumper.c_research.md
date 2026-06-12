# Research: sources/linux/tools/bpf/bpftool/btf_dumper.c

## Purpose
This file implements recursive dumping of data values according to BTF type metadata, plus helpers for printing BTF function signatures and source line information. It is used by bpftool paths that need to display typed map/program data and BTF line annotations.

## Important APIs/Data Structures
The central public APIs are `btf_dumper_type()`, `btf_dumper_type_only()`, `btf_dump_linfo_plain()`, `btf_dump_linfo_json()`, and `btf_dump_linfo_dotlabel()`. Internal handlers cover BTF ints, structs/unions, arrays, enums, enum64, pointers, modifiers, vars, datasecs, bitfields, and 128-bit integers. `struct btf_dumper` supplies the BTF object, JSON writer, plain-text mode, and `prog_id_as_func_ptr` behavior.

## Control Flow
`btf_dumper_type()` calls `btf_dumper_do_type()`, which switches on BTF kind and recursively descends into member, array element, modifier, variable, and datasec types. Integer dumping handles bitfields, signed/unsigned/char/bool encodings, and 128-bit values. Pointer dumping can resolve a small integer program ID into a function-pointer-like display by querying program BTF.

## Dependencies
It depends on libbpf BTF APIs, BPF program info syscalls, JSON writer helpers, endian bitfield macros, and `linux/btf.h` layout macros. Source-line output depends on BTF line info records and bpftool global JSON writer state.

## Integration Points
The dumper is used by bpftool commands that render typed values or translated-program annotations. `cfg.c` uses dot-label line-info formatting indirectly through xlated dumper integration. `btf.c` complements this file by dumping type metadata rather than concrete data values.

## Risks
The recursive walker trusts BTF type IDs and data pointer sizes supplied by callers. Bitfield and 128-bit handling is endian-sensitive. Pointer-as-program-ID mode performs kernel lookups that can fail or race with program removal. Unsupported or forward kinds return errors after partially writing output.

## Test/Build Signals
Good signals include typed dumps for ints, chars, bools, arrays as strings and arrays, structs with bitfields, enums/enum64, datasecs, and pointer values. Line-info tests should cover plain, JSON, and DOT label escaping with and without file/line columns.
