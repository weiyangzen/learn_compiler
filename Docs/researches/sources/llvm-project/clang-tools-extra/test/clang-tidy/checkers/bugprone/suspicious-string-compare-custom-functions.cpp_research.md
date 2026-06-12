# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-string-compare-custom-functions.cpp

## Purpose
This fixture tests `bugprone-suspicious-string-compare` with custom comparison functions supplied through configuration: `my_strcmp` and `my_strncmp`.

## Important APIs/Data Structures
The file declares `int my_strcmp(const char *, const char *)` and `int my_strncmp(const char *, const char *, unsigned long)`.

## Control Flow
`TestCustomCompareFunctions` uses both functions as raw `if` conditions, compares `my_strcmp(...) == 1`, and includes a valid `== 0` case. Fix checks add `!= 0` to implicit boolean uses.

## Dependencies
The RUN line configures `bugprone-suspicious-string-compare.StringCompareLikeFunctions: 'my_strcmp;my_strncmp'`.

## Integration Points
It validates option parsing, custom function matching, and reuse of the same suspicious-result logic used for built-in `strcmp`-family APIs.

## Risks
Incorrect configuration matching could either ignore project-specific comparison wrappers or warn on unrelated functions with the same short name.

## Test/Build Signals
Passing means configured custom comparison functions produce implicit-comparison warnings, suspicious-constant warnings, and `!= 0` fix-its matching recognized standard string comparison functions.
