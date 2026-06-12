# Research: sources/llvm-project/clang-tools-extra/test/clang-include-fixer/Inputs/fake_yaml_db.yaml

## Purpose
This file is a YAML symbol-database fixture for clang-include-fixer tests. It models include-fixer lookup records and lets tests exercise symbol matching, ranking, merge, or fuzzy lookup behavior without invoking a real indexer.

## Important APIs/Data Structures
- YAML keys: Name, Contexts, ContextType, ContextName, FilePath, Type, Seen, Used
- Symbol names in fixture: foo, a, b, foo_bar, a, b, bar, a, ... plus 10 more
- Header paths in fixture: foo.h, foobar.h, ../include/bar.h, ../include/bar.h, ../include/zbar.h, var.h, test/clang-include-fixer/baz.h


## Control Flow
- There is no runtime control flow in this fixture; control passes through tests that substitute paths, load the database, and query its records.


## Dependencies
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.
- Consumed as data by lit tests; it depends on the schema expected by the relevant tool rather than on compiled code.


## Integration Points
- Integrated by neighboring clang-include-fixer tests via explicit -input, -db, compile_commands.json, or copied fixture paths.


## Risks
- Schema drift in the tool database format can silently invalidate this fixture until a consuming test fails.


## Test/Build Signals
- No standalone RUN line; signal comes from consuming tests that include or copy this fixture.
- Fixture validity is indirectly checked when database-loading tests complete without parse or lookup failures.
- File size signal: 71 source line(s), useful for spotting accidental truncation in future edits.

