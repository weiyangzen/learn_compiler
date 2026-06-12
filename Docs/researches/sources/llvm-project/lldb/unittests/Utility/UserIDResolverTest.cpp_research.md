# Research: sources/llvm-project/lldb/unittests/Utility/UserIDResolverTest.cpp

## Purpose
Tests UserIDResolver's caching behavior for user and group name lookups, including negative results.

## Important APIs/Data Structures
UserIDResolver, DoGetUserName, DoGetGroupName, GetUserName, GetGroupName, gmock MOCK_METHOD and EXPECT_CALL.

## Control Flow
A mock resolver expects exactly one backend lookup for each queried id. Public getters are called twice for successful and missing ids, proving both hits and misses are cached.

## Dependencies
Depends on lldb/Utility/UserIDResolver.h, gtest, and gmock.

## Integration Points
User/group resolution appears in process, file, and platform displays; caching avoids repeated host NSS/syscall lookups and stabilizes formatting.

## Risks
Negative-result caching means transient account changes are not reflected during resolver lifetime. Tests do not cover cache invalidation because the class does not expose it here.

## Test/Build Signals
Gmock call counts are the main signal, paired with exact optional StringRef result checks.
