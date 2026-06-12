# Research: sources/gcc/libgrust/rustc-lib/core/src/unicode/printable.py

## Purpose
This script generates the Rust source in `unicode/printable.rs`. It downloads or reads Unicode character-class data, identifies non-printable code points, compresses them into table form, and emits Rust code for fast `is_printable(char)` checks.

## Important APIs/Data Structures
- `Codepoint = namedtuple('Codepoint', 'value class_')` is the script’s basic parsed record.
- `get_file` fetches `UnicodeData.txt`, using a local basename first and falling back to `curl -O`.
- `get_codepoints` parses semicolon-delimited Unicode rows, expands `<First>/<Last>` ranges, and fills unspecified code points up to `0x110000`.
- `get_escaped` filters code points whose general category is one of `Cc Cf Cs Co Cn Zl Zp Zs`, excluding ASCII space.
- `to_ranges` coalesces sorted code points into ranges, with explicit split boundaries at `0x10000` and `0x20000`.
- `compress_singletons` and `compress_normal` encode sparse and range data into compact table forms.
- `print_singletons`, `print_normal`, and `main` emit the Rust implementation and constant tables.

## Control Flow
- `main` obtains Unicode data, iterates all code points, and partitions non-printable ranges into BMP page 0, BMP page 1, and `extra` planes above `0x20000`.
- Single-code-point and two-code-point ranges are stored as singleton byte tables; longer ranges are normalized into alternating printable/non-printable run lengths.
- The script then prints Rust code: first the `check` helper and `is_printable` function, then the generated singleton/range constants.
- Range splitting at `0x10000` and `0x20000` is deliberate so the Rust side can dispatch by plane with `u16` lower halves for the first two chunks.

## Dependencies
- Uses Python standard library modules `collections`, `csv`, `os`, and `subprocess`.
- Depends on Unicode upstream data file `http://www.unicode.org/Public/UNIDATA/UnicodeData.txt`.
- Assumes `curl` is available when the file is not already present locally.

## Integration Points
- Its sole output target is [printable.rs](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/src/unicode/printable.rs), which includes a “generated, do not edit” banner naming this script.
- The emitted Rust function is used by libcore Unicode/display internals to decide whether characters are printable.
- Updating Unicode data or changing compression logic here directly changes runtime character classification behavior.

## Risks
- Network dependence on `curl` and the Unicode URL can make regeneration non-reproducible in restricted environments.
- The compression format is custom; a bug here can silently generate incorrect tables while still producing valid Rust.
- `get_codepoints` assumes correct `<First>/<Last>` pairing and raises `ValueError` on malformed data.
- The use of plain HTTP rather than HTTPS is a supply-chain/integrity concern if regeneration happens on untrusted networks.

## Test/Build Signals
- The generated Rust file has a deterministic structure, so regeneration diffs are the primary validation signal.
- The script performs internal assertions such as compressed length bounds and malformed-range checks, which provide early failure during generation.
- Build success for consumers depends on the emitted Rust syntax and on `is_printable` remaining semantically aligned with expected Unicode categories.
