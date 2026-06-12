# Research: sources/linux/scripts/get_maintainer.pl

## Purpose
This Perl tool determines maintainers, reviewers, mailing lists, SCM URLs, status, subsystem names, web links, and bug links for patch files or named source files using MAINTAINERS metadata, optional keywords, file content, and VCS history.

## Important APIs/Data Structures
Global option variables control email categories, git/hg history, blame, output roles, deduplication, mailmap, and section reporting. `@typevalue` stores parsed MAINTAINERS entries as `TYPE:value`. `@files`, `@fixes`, `@keyword_tvi`, and `@file_emails` capture patch/file-derived inputs. `%VCS_cmds_git` and `%VCS_cmds_hg` define command templates and regexes for SCM integration.

## Control Flow
Startup reads optional `.get_maintainer.conf` and ignore files, parses options, validates tree context, reads MAINTAINERS files, reads `.mailmap`, then turns arguments or stdin patches into file paths, line ranges, Fixes commits, and keyword matches. `get_maintainers()` matches sections and optional VCS data, deduplicates/merges emails, and output routines print selected categories.

## Dependencies
It depends on Perl modules `Getopt::Long`, `Cwd`, `File::Find`, `File::Spec::Functions`, optional git or hg, MAINTAINERS files, `.mailmap`, and RFC822 parsing helpers in the same script.

## Integration Points
Developers and submission scripts use it to produce CC lists. It understands kernel MAINTAINERS field semantics, git format-patch output, `Fixes:` tags, `git blame`, and mailing-list roles.

## Risks
It is regex-heavy and has many global option interactions. VCS commands can be slow, particularly blame. Pattern depth and keyword matching affect result breadth. File-email scraping is best-effort and may find false positives.

## Test/Build Signals
Signals include `--self-test` diagnostics for MAINTAINERS quality, correct behavior for `-f` file mode and patch mode, valid RFC822 address filtering, and expected git/hg command results when history options are enabled.
