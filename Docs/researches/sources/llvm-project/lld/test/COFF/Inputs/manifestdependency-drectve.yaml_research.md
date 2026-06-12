# Research: sources/llvm-project/lld/test/COFF/Inputs/manifestdependency-drectve.yaml

## Purpose
COFF object with only a `.drectve` section containing `/manifestdependency` directives. It tests lld's ability to parse manifest dependency options from object directives.

## Important APIs/Data Structures
Uses AMD64 COFF, `.drectve` with `IMAGE_SCN_LNK_INFO` and `IMAGE_SCN_LNK_REMOVE`, and hex-encoded directive text for two quoted `/manifestdependency:` options.

## Control Flow
The linker reads the directive section, appends manifest dependency entries to manifest generation state, and removes `.drectve` from the final image.

## Dependencies
Depends on COFF directive parsing, command-line tokenizer behavior for quoted strings, and manifest generation support.

## Integration Points
Used in manifest dependency tests that inspect generated manifest XML or linker option handling.

## Risks
Quoting is part of the test. Reformatting the directive payload can change tokenization and lose coverage for embedded `=` and quoted values.

## Test/Build Signals
Expected signals are generated/collected manifest dependencies `foo='bar'` and `baz='quux'`, with no `.drectve` in final output.

