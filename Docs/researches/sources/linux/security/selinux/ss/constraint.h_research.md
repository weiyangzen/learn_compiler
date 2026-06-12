# Research: sources/linux/security/selinux/ss/constraint.h

## Purpose

This header defines SELinux constraint expression structures. Constraints add checks beyond type enforcement and role rules, commonly for user/role/type transitions and MLS relationships.

## Important APIs/Data Structures

- `CEXPR_MAXDEPTH` caps evaluation stack depth for constraint expressions.
- `struct constraint_expr` represents a linked expression node with expression type, selected attributes, operation, name bitmap, optional type set, and next pointer.
- Expression types include logical nodes and comparisons against attributes or named sets.
- Attribute flags select source/target/extra target user, role, type, and MLS low/high level combinations.
- Operators include equality, inequality, dominance, dominated-by, and incomparability.
- `struct constraint_node` links constrained permission masks to expression chains.

## Control Flow

The header does not implement evaluation; policydb/services code builds and walks linked `constraint_expr` chains when validating whether constrained permissions are allowed. Expressions combine attribute comparisons and name-set membership with logical operations.

## Dependencies

It depends on `ebitmap.h` for named user/role/type/category sets and forward use of `struct type_set`.

## Integration Points

Constraint nodes are attached to class policy data and are evaluated by the security server during access checks and transition validation. MLS code supplies dominance helpers used by constraint evaluators.

## Risks

Expression depth, linked-list ownership, and bitmap/type-set destruction must be managed by policydb code. Attribute flag combinations can reference MLS levels or special validate-transition targets, so evaluators must handle object classes and transition contexts consistently.

## Test/Build Signals

Policy tests should include constrained permissions, validate-transition constraints, MLS dominance/incomparability checks, and malformed expression depth/operator handling in the policy loader.
