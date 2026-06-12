# Research: sources/llvm-project/flang/include/flang/Parser/dump-parse-tree.h

## Purpose
Defines `Fortran::parser::ParseTreeDumper`, a visitor that renders Flang parse-tree nodes to an `llvm::raw_ostream` for debugging, diagnostics, and parser development. The file also provides the `DumpTree()` convenience template that walks any parse-tree object with the dumper.

## Important APIs/Data Structures
- `ParseTreeDumper` owns formatting state: indentation depth, output stream reference, optional `AnalyzedObjectsAsFortran`, and a flag tracking whether the current output line is empty.
- `DumpTree(out, x, asFortran)` constructs a dumper, calls `Walk(x, dumper)`, and returns the stream.
- `GetNodeName()` overloads map primitive values, format-specification structures, parser node types, OpenACC/OpenMP enum values, and generated clause names to printable labels.
- `GetMemberNames<T>()` formats `common::EnumSet` members by iterating and using the owning type's `EnumToString()`.
- The `NODE`, `NODE_NAME`, `NODE_ENUM`, and `NODE_ENUMSET` macros generate the large set of node-name overloads for parse-tree classes and enumerations.

## Control Flow
- `DumpTree()` delegates traversal to `parse-tree-visitor.h`'s `Walk()` overload set.
- Generic `Pre()` computes an optional Fortran spelling with `AsFortran()`, prints either a full node line or a prefix for wrapper/union nodes, and returns `true` so children are visited.
- Generic `Post()` either closes a pending wrapper/union prefix line or decreases indentation after a fully printed node.
- Specialized `Pre()`/`Post()` overloads suppress structural noise for `CharBlock`, `Statement`, `UnlabeledStatement`, `common::Indirection`, tuples, and variants, while still allowing their children to be traversed.
- `AsFortran()` prefers semantic renderings from `AnalyzedObjectsAsFortran` for typed expressions, assignments, and calls, then falls back to literal source spelling or primitive string conversion.

## Dependencies
- Depends on parse-tree definitions, traversal support, unparsing support, format-specification nodes, and parser tools from the same parser subsystem.
- Uses LLVM stream utilities plus OpenMP/OpenACC generated enum-name helpers.
- Uses Flang common utilities including enum sets, indirection, idioms, and Fortran support types.

## Integration Points
- Integrates directly with `Walk()` from `parse-tree-visitor.h`; any new parse-tree shape must be walkable for dumping to see it.
- The node-name list must track parse-tree classes and directive clause sets from `parse-tree.h` and LLVM generated OpenACC/OpenMP include files.
- The optional `AnalyzedObjectsAsFortran` hook connects parse-tree dumping to later semantic analysis objects, producing richer output when typed information is available.

## Risks
- The manually maintained node-name overload list can drift from parse-tree definitions, causing missing overloads or less useful generic output for new nodes.
- Macro-generated OpenACC/OpenMP clause names depend on generated `.inc` files and preprocessor switches matching LLVM frontend expectations.
- Output shape is sensitive to visitor traversal rules; changes in `parse-tree-visitor.h` can alter dumper output without touching this header.
- `AsFortran()` only renders selected semantic objects, so callers must not treat dumped Fortran fragments as a complete unparse of every node.

## Test/Build Signals
- Build signals include successful compilation of all `GetNodeName()` overloads against current parser, format, OpenACC, and OpenMP types.
- Useful test signals are stable parse-tree dump output for representative Fortran programs, including literals, typed expressions, OpenACC/OpenMP constructs, and wrapper-heavy parse nodes.
- Regression coverage should catch additions to parse-tree node classes that need explicit dumper names.
