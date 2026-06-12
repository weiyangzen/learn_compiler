# Research: sources/linux/scripts/bpf_doc.py

## Purpose

`bpf_doc.py` parses BPF API documentation from `include/uapi/linux/bpf.h` and generates RST manual pages, JSON descriptions, or a C helper header for eBPF helpers and syscall commands.

## Important APIs and Data Structures

- Data classes: `APIElement` stores `proto`, `desc`, and `ret`; `Helper` extends it with attributes and parsed prototype fields.
- Parser: `HeaderParser` reads the BPF header, extracts syscall command docs, helper docs, enum/macro definitions, and validates ordering/counts.
- Printers: `Printer`, `PrinterRST`, `PrinterHelpersRST`, `PrinterSyscallRST`, `PrinterHelpersHeader`, `PrinterHelpersJSON`, and `PrinterSyscallJSON` format parsed data.
- Globals include `helpersDocStart`, `ATTRS`, `linuxRoot`, default `bpfh`, and the nested `printers` dispatch table.

## Control Flow

`parse_and_dump()` parses CLI flags, creates a `HeaderParser`, runs it, selects an output format, instantiates the appropriate printer for the `helpers` or `syscall` target, and prints to stdout. `HeaderParser.run()` parses syscall documentation and enum values, parses helper documentation and `___BPF_FUNC_MAPPER`, then validates that helpers exist, are grouped, have unique IDs, and appear in enum order.

RST printers emit manual-page content with descriptions and return text. JSON printers serialize API elements. The header printer maps kernel types to BPF program-facing types, emits forward declarations and optional helper attributes, and generates static function-pointer helper declarations indexed by helper enum values.

## Dependencies

The script depends on Python 3, `argparse`, `json`, `re`, `subprocess`, and the format of `include/uapi/linux/bpf.h`. RST output optionally queries `git describe`, `make kernelversion`, and `git log -L` for version/date metadata.

## Integration Points

It integrates with BPF documentation generation, man-page generation, bpftool or tooling consumers of JSON, and BPF program helper headers. It is tightly coupled to documentation blocks and enum/macro definitions in the UAPI BPF header.

## Risks

Regex parsing is strict; small documentation-format changes can stop extraction or miscount helpers. The default `attrs=[]` argument in `Helper.__init__()` is mutable, though current use passes parsed lists or uses it read-only. Type mapping in `PrinterHelpersHeader` must be kept current with new helper argument types. Validation intentionally fails when docs and `___BPF_FUNC_MAPPER` diverge.

## Test and Build Signals

Signals include successful `scripts/bpf_doc.py helpers`, `scripts/bpf_doc.py syscall`, `--json`, and `--header` runs against the current BPF UAPI header, matching documented helper/syscall counts, and generated RST/JSON/header output accepted by downstream documentation or BPF build tooling.
