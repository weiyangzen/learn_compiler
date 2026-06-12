# Research: sources/llvm-project/flang/lib/Semantics/check-omp-metadirective.cpp

## Purpose

`check-omp-metadirective.cpp` implements semantic checks for OpenMP `METADIRECTIVE`, context selectors, trait sets, trait selectors, trait properties, trait scores, and directive specifications embedded in metadirective clauses. It validates duplicate trait sets and traits, allowed trait names per set, property-list shapes, selected trait-specific constraints, and context-stack behavior for metadirective variants.

## Important APIs/Data Structures

- `OmpStructureChecker::Enter(const parser::OmpClause::When &)` validates the `WHEN` clause and its modifiers.
- `Enter/Leave(const parser::OmpContextSelector &)` manage `ContextSelectorNest` and check repeated trait-set names.
- `GetTraitPropertyList()` returns a trait's property list or a static empty list.
- `GetClauseFromProperty()` maps trait properties expressed as names, clauses, or extensions to `llvm::omp::Clause` IDs.
- `CheckTraitSelectorList()` detects duplicate trait names within one trait set.
- `CheckTraitSetSelector()` applies the table of allowed traits, directive-trait allowance, extension-trait allowance, and score allowance by trait-set kind.
- `VerifyTraitPropertyLists()` checks whether properties have the expected syntactic kind: names, clauses, or scalar expressions.
- `CheckTraitADMO()`, `CheckTraitCondition()`, `CheckTraitDeviceNum()`, `CheckTraitRequires()`, and `CheckTraitSimd()` perform trait-specific semantic checks.
- Metadirective enter/leave handlers manage `MetadirectiveNest` and directive context stack entries.

## Control Flow

Context selector entry pushes a nest marker and iterates all trait sets. It records visited trait-set names to report repeats, then calls `CheckTraitSetSelector()` for each set. Trait-set checking first rejects duplicate trait names, then validates whether each trait is permitted for its set, whether directive or extension traits are allowed, whether any score expression is valid, and finally delegates detailed trait property checks.

Property verification runs before detailed trait checks. This prevents later code from assuming a clause, expression, or name property when the parse tree actually contains another variant. Trait-specific checks then enforce single-property requirements, logical condition type, memory-order clause sets for `atomic_default_mem_order`, requirement clauses for `requires`, and declare-simd-compatible clauses for `simd`.

Metadirective directive specifications are pushed as directive contexts only while inside a metadirective nest. For delimited metadirectives, the checker also verifies that selected directives requiring an end directive are suitable, unless the directive is `NOTHING`.

## Dependencies

- Includes `check-omp-structure.h`.
- Uses parser character utilities, message objects, parse-tree variants, and OpenMP modifier utilities.
- Uses semantic OpenMP modifier verification, OpenMP utilities, expression type helpers, and general semantic tools.
- Uses LLVM OpenMP directive and clause enums plus legality helpers.

## Integration Points

This file integrates metadirectives with the same `OmpStructureChecker` directive context used for ordinary OpenMP constructs. It relies on parser support for trait selectors and property variants, and on LLVM OpenMP metadata for clause and directive legality. It also enters a special metadirective nest so standalone `OmpDirectiveSpecification` nodes inside `WHEN` clauses are checked in the right context.

## Risks

- Some trait property domains are intentionally unchecked because their valid values are implementation-defined or lack a portable schema.
- `GetClauseFromProperty()` accepts string or extension property names that match OpenMP clause names, so diagnostics must carefully distinguish syntactic clause objects from name-like clause references.
- The `TraitSetConfig` table is a local static mapping; OpenMP specification changes require manual updates.
- Detailed trait checks assume `VerifyTraitPropertyLists()` has accepted property shapes, so call ordering is important.

## Test/Build Signals

Tests should cover duplicate trait sets, duplicate traits, invalid traits for each set, invalid score expressions, invalid property syntactic kinds, `atomic_default_mem_order` requiring exactly one memory-order clause, `condition` requiring one logical expression, `requires` and `simd` clause-set validation, extension trait allowances, and directive context behavior for delimited and undelimited metadirectives.
