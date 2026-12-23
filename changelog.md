## 0.12.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1. Pinned gson 2.15.0 on both the compile and runtime classpaths.

## 0.11.0

Trust only auth's published key set for access tokens (micronaut-utility-beans 3.0.0): tokens signed with the former
shared HS512 key are refused, and the key set loads at startup and refreshes in the background, so requests never fetch
keys themselves.

## 0.10.0

Verify access tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0): RS256 tokens signed by a key in
auth's published key set are accepted alongside legacy HS512 tokens, which still need `signingKey`.

## 0.9.0

Update to the latest dependencies.

## 0.8.0

Upgrade to Micronaut 5.0.0, Java 25, Gradle latest. Updated build plugins and dependencies.

## 0.7.0

Update dependencies

## 0.6.0

Update dependencies to include deploy and test events

## 0.5.0

Micronaut upgrade
