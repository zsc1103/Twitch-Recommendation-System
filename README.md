# Twitch Recommendation System

**Tech Stack:** Java, Spring Boot, Elasticsearch, Redis, Docker

## Overview
A personalized content recommendation system inspired by Twitch, focusing on scalable search and ranking.  
It demonstrates hybrid ranking using BM25 relevance scoring and TTL-based caching for performance optimization.

## Architecture
- **Backend Framework:** Spring Boot (REST API layer)
- **Search Engine:** Elasticsearch for full-text and semantic search  
- **Cache Layer:** Redis for user session caching and response acceleration  
- **Deployment:** Containerized with Docker Compose

## Key Features
- Designed RESTful APIs for content retrieval and search ranking  
- Implemented BM25 scoring model in Elasticsearch  
- Used Redis TTL cache to speed up repeated user queries  
- Supported dynamic content recommendations based on user history  

## Outcome
Reduced query latency by over 50% while improving content relevance and scalability.
