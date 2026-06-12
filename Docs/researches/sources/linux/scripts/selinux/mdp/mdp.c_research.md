# Research: sources/linux/scripts/selinux/mdp/mdp.c

## Purpose
`mdp.c` is the "make dummy policy" host tool. It emits a SELinux policy with one broad type that has full rights to itself, plus a matching file contexts file.

## Important APIs/Data Structures
It defines `struct security_class_mapping` to match included SELinux class maps, then includes `classmap.h`, `initial_sid_to_string.h`, and `policycap_names.h`. Important output macros are `FS_USE()` and `GENFSCON()`, and optional MLS constants such as `SYSTEMLOW`, `SYSTEMHIGH`, `SUBJUSERROLETYPE`, and `OBJUSERROLETYPE`.

## Control Flow
`main()` parses optional `-m`, opens the policy output, prints classes, SIDs, class permissions, optional MLS constraints, all policy capabilities, a single `base_t` type/role/user, broad allow rules, default SIDs, filesystem labeling rules based on kernel config macros, and genfs contexts. It then writes root and wildcard file contexts.

## Dependencies
It depends on generated Linux/SELinux headers, kernel config macros, standard C I/O, and the caller-provided output filenames.

## Integration Points
`install_policy.sh` invokes `./mdp -m policy.conf file_contexts`, then compiles the emitted policy with `checkpolicy`.

## Risks
The generated policy is permissive and intentionally broad, not a production policy. Its correctness depends on included class maps matching the target kernel. Any typo in generated filesystem names or config conditionals affects labeling behavior.

## Test/Build Signals
Successful execution writes both requested files. Further validation is `checkpolicy -M -o policy.$VERS policy.conf` succeeding and `setfiles` accepting the generated contexts.
