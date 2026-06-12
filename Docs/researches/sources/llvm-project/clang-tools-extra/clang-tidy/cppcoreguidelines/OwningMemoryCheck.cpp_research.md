# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/OwningMemoryCheck.cpp

## Purpose
Provides implementation for `OwningMemoryCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `OwningMemoryCheck`, `hasCallOperator`, `hasLambdaBody`, `OwningMemoryCheck::storeOptions`, `OwningMemoryCheck::registerMatchers`, `OwningMemoryCheck::check`, `OwningMemoryCheck::handleDeletion`, `OwningMemoryCheck::handleLegacyConsumers`, `OwningMemoryCheck::handleExpectedOwner`, `OwningMemoryCheck::handleAssignmentAndInit`, `OwningMemoryCheck::handleAssignmentFromNewOwner`, `OwningMemoryCheck::handleReturnValues`; options: `LegacyResourceProducers`, `LegacyResourceConsumers`; matcher bindings: `deleted_variable`, `delete_expr`, `legacy_consumer`, `owner_assignment`, `owner_initialization`, `owner_member_initializer`, `bad_owner_creation_assignment`, `bad_owner_creation_variable`, `expected_owner_argument`, `bad_owner_creation_argument`, `bad_owner_creation_parameter`, `scope`; diagnostics include: `deleting a pointer through a type that is`; `variable declared here`; `calling legacy resource function without passing a 'gsl::owner<>'`; `expected argument of type 'gsl::owner<>'; got %0`; `expected assignment source to be of type 'gsl::owner<>'; got %0`; language gate: C++11.

## Control Flow
Clang-tidy calls `storeOptions`, `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`.

## Dependencies
includes `"OwningMemoryCheck.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `<string>`; namespace context `clang::tidy::cppcoreguidelines`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `OwningMemoryCheck.h` and registered through the owning `cppcoreguidelines` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
template instantiation handling can suppress or duplicate diagnostics; source comments identify known incomplete behavior; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; option round-trip and behavior tests for `LegacyResourceProducers`, `LegacyResourceConsumers`; language-mode gating checks.
