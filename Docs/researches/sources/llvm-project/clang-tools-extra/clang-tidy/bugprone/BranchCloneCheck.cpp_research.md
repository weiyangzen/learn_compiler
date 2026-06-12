# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/BranchCloneCheck.cpp

Purpose
- Implements `bugprone-branch-clone`, detecting duplicated code in `if`/`else` chains, consecutive `switch` branches, ternary true/false expressions, and nested identical `if` conditions.

Important APIs/data structures
- Uses `SwitchBranch = SmallVector<const Stmt *, 2>` for grouped switch-case statement sequences.
- Relies on `tidy::utils::areStatementsIdentical` for most clone comparisons.
- Defines helpers `areSwitchBranchesIdentical()`, `isFallthroughSwitchBranch()`, and local `isIdenticalStmt()` for inner-if condition comparison.
- Uses `RecursiveASTVisitor` to detect fallthrough attributes while ignoring lambdas, declarations, nested switches, and nested cases/defaults.

Control flow
- `registerMatchers()` binds top-level `if` statements with `else`, all `switch` statements, conditional operators, and if-statements with descendant ifs.
- `check()` dispatches by binding: simple if/else compares then and else; if/else chains collect branch bodies and report duplicate families; ternary compares true/false expressions.
- For switches, it partitions compound-body children into branches starting at `SwitchCase`, skips fallthrough branches, and reports consecutive identical groups.
- For nested ifs, it compares the outer condition with the first statement inner if condition inside a compound `then`.

Dependencies
- Depends on `../utils/ASTUtils.h`, Clang AST/lexer APIs, `clang/Analysis/CloneDetection.h`, and AST matchers.
- Uses `Lexer::getLocForEndOfToken` for note locations.

Integration points
- Registered under `bugprone-branch-clone` and compiled in the bugprone library.
- Header sets traversal to `TK_IgnoreUnlessSpelledInSource`, which affects all matchers here.

Risks
- Clone comparison is intentionally syntactic/type-I; equivalent but rewritten expressions are not detected.
- `isIdenticalStmt()` has a suspicious duplicated `return false` in the integer-literal bit-width branch, but it is functionally unreachable after the first return.
- Switch branch partitioning ignores deeper case labels and control-flow effects except explicit fallthrough attributes, so edge-case switch structure needs regression tests.
- Side-effect and macro handling suppresses some duplicates to reduce false positives.

Test/build signals
- Tests should cover simple if/else, else-if chains, switch consecutive clones, fallthrough annotations, ternary duplicates, nested identical if, macros, side effects, labels, and source-range notes.
