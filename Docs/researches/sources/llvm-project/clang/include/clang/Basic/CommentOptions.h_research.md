# Research: sources/llvm-project/clang/include/clang/Basic/CommentOptions.h

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/CommentOptions.h`
Small POD-style configuration object for comment parsing. `CommentOptions` currently exposes `BlockCommandNames` and `ParseAllComments`, controlling which commands are treated as block commands and whether ordinary comments are upgraded into doc comments. It integrates with the comment parser and tools that want broader comment extraction behavior. Risk is low; the main behavior sensitivity is that these settings materially change comment AST shape and what comments downstream tools see.
