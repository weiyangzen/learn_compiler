# Research: sources/linux/security/selinux/ss/conditional.h

## Purpose

This header defines the in-memory representation and API for SELinux conditional policy expressions and conditional AV rule lists.

## Important APIs/Data Structures

- `COND_EXPR_MAXDEPTH` caps expression evaluation stack depth.
- `struct cond_expr_node` stores an operator or boolean operand, with operator constants from `COND_BOOL` through `COND_NEQ`.
- `struct cond_expr` stores an array of expression nodes in reverse-polish order.
- `struct cond_av_list` stores pointers to avtab nodes controlled by one expression branch.
- `struct cond_node` stores current state, expression, true-list, and false-list.
- Public functions cover init/destroy, boolean indexing, read/write, decision computation, evaluation, and policydb duplication.

## Control Flow

Policy loading builds booleans and `cond_node` arrays, then evaluation toggles the referenced avtab nodes by setting or clearing `AVTAB_ENABLED`. Decision computation uses the conditional avtab only for enabled entries.

## Dependencies

The header depends on `avtab.h`, `symtab.h`, `policydb.h`, and the public SELinux conditional include under `../include/conditional.h`.

## Integration Points

It is used by policydb loading/destruction, service-layer AV computation, and selinuxfs boolean handling. It bridges policy booleans to avtab rule activation.

## Risks

The `cond_av_list` stores pointers into `te_cond_avtab`, so avtab lifetime must outlive conditional nodes. Expression node validity depends on policy boolean counts and is checked during read; callers should not construct unchecked expressions.

## Test/Build Signals

Build signals include agreement with public conditional constants. Runtime signals include correct boolean indexing, policy reload duplication, and AV decision changes when booleans are toggled.
