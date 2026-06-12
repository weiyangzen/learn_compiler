# Research: sources/llvm-project/clang-tools-extra/test/clang-move/Inputs/database_template.json

## Purpose
This file is a JSON fixture for clang-move tests. It supplies a compile-command or database template used by neighboring lit tests, with placeholders expanded in temporary directories.

## Important APIs/Data Structures
- JSON compile-command entry keys: command, directory, file


## Control Flow
- There is no runtime control flow in this fixture; control passes through tests that substitute paths, load the database, and query its records.


## Dependencies
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.
- Consumed as data by lit tests; it depends on the schema expected by the relevant tool rather than on compiled code.


## Integration Points
- Integrated by neighboring clang-move tests via explicit -input, -db, compile_commands.json, or copied fixture paths.


## Risks
- Schema drift in the tool database format can silently invalidate this fixture until a consuming test fails.
- Move tests are sensitive to include guards, namespace closing comments, helper declarations, and compile database path substitution.


## Test/Build Signals
- No standalone RUN line; signal comes from consuming tests that include or copy this fixture.
- Fixture validity is indirectly checked when database-loading tests complete without parse or lookup failures.
- File size signal: 7 source line(s), useful for spotting accidental truncation in future edits.

