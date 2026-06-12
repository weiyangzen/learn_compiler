# Research: sources/gcc/libgcobol/posix/bin/udf-gen

## Purpose
`udf-gen` is a Python 3 code generator that parses C function prototypes and emits ISO COBOL user-defined function wrappers for POSIX calls. It is the main synthesis step that turns scraped manpage declarations into callable COBOL bindings.

## Important APIs/data structures
- `starify(param)` recursively peels pointer declarators and qualifiers into a star-string plus base AST node.
- `parameter_str`, `using_str`, and `linkage_str` map `pycparser` AST nodes to:
  - human-readable C comments,
  - COBOL `USING` parameter clauses,
  - COBOL `Linkage Section` items.
- `VisitPrototypes(c_ast.NodeVisitor)` walks `Decl` nodes, deduplicates function names with `self.done`, and prints complete COBOL function bodies.
- `process(srcfile)` runs `pycparser.parse_file(..., use_cpp=True)` and visits the resulting AST.
- `main` handles `-D`, `-I`, and `--help` options and defaults to reading `/dev/stdin`.
- Global `cpp_args` seeds `pycparser` with fake libc includes unless `CPATH` or `C_INCLUDE_PATH` is set.

## Control flow
Input text is preprocessed through `pycparser`. For each function declaration, the visitor derives C parameter strings, COBOL linkage records, argument passing mode (`By Value` for integer-like scalars, otherwise `By Reference`), and return metadata. The script then prints a full COBOL function definition, including a comment containing the original C signature, `Identification Division`, `Linkage Section`, `Procedure Division`, and a `Call` to the real C symbol. Some pointer-backed string items receive a trailing `Inspect Backward ... Replacing Leading Space By Low-Value` fixup before the call.

## Dependencies
- Python 3 standard modules: `sys`, `os`, `getopt`, `re`, `copy`.
- Third-party parsing stack: `pycparser`, `pycparser.plyparser.ParseError`.
- Requires a working C preprocessor environment and, ideally, fake libc include directories.

## Integration points
- Consumes the `.scr` output produced by `scrape.awk` or equivalent header-like text.
- Emitted COBOL is used by the `libgcobol` POSIX UDF layer and compiled by `gcobol`.
- Hardcoded assumptions around simple scalar and pointer types reflect the runtime shim interfaces defined in the POSIX area.

## Risks
- The script openly does not support struct parameters and therefore cannot fully generate wrappers for APIs like `stat(2)`.
- Type mapping is heuristic and incomplete: arrays become `OCCURS 100`, several scalar types collapse to `PIC 9(8) Usage COMP`, and variadic functions emit `...`, which is explicitly a COBOL syntax error.
- The hardcoded fake include path is environment-specific; if it is invalid and include env vars are not set, parsing can fail.
- Some debug scaffolding remains, such as an `execve` branch calling `param.show()`.

## Test/build signals
- A successful run produces syntactically valid COBOL wrapper source on stdout.
- The real signal is whether generated wrappers compile under `gcobol` and behave correctly in `posix/t` tests.
- Parse failures surface as `ParseError` on stderr with process exit `1`; option misuse exits `2`.
